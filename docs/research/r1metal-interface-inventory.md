# r1metal interface inventory — reuse map for the R1 walkie-talkie appliance

Research date: 2026-12-13. Source tree (READ-ONLY): `r1metal-rabbit-r1-source/` — Rust workspace,
GPL-2.0-or-later, v0.2.0 (`Cargo.toml`). We boot their kernel (4.19.191-r1metal) already, so the
question throughout is: what does their **userspace init/config** do that ours must replicate.

All paths below are relative to `r1metal-rabbit-r1-source/`. Confidence labels: **[H]** high
(directly cited in code/docs), **[M]** medium (strong inference), **[L]** low / needs on-device check.

---

## 1. Repo map

Workspace members (`Cargo.toml:3`): `crates/funcore`, `crates/image`, `crates/impshell`, `crates/flasher`.
262k lines of Rust, 843 files, 265 kernel patches, 32 doc pages (`README.md:13`).

| Component | Role | Key dirs/files for us |
|---|---|---|
| `crates/funcore` (r1-funcore) | **Functional core**: `no_std`, zero deps, no I/O — all decisions. Contains the *entire UI framework* (`src/ui/`, `src/gfx/`), codecs (AAC/Opus/VP8/VP9/H264/JPEG/MP4), sound *policy* (`src/hw/sound/card.rs`), evdev *decoding* (`src/input/`), WiFi, Signal, OpenAI client, storage logic | `src/hw/sound/card.rs`, `src/input/evdev.rs`, `src/gfx/panel.rs`, `src/ui/` |
| `crates/impshell` (r1-impshell) | **Imperative shell**: one static musl binary that *is* `/init` (process 1) and the whole app (`src/main.rs:1`, `src/pid1.rs`). All syscalls: framebuffer, ALSA ioctls, evdev reads, backlight sysfs, uevents, devnode creation | `src/display/fb.rs`, `src/display/backlight.rs`, `src/sound/{pcm,mixer,mod}.rs`, `src/input/mod.rs`, `src/sys/devnodes.rs` |
| `crates/flasher` (the `r1` tool) | Build + flash + backup. **Builds the boot image**: swaps kernel/dtb/ramdisk into stock boot.img (`src/build/pack.rs`), extracts driver firmware blobs from stock `super.img` into the ramdisk (`src/build/blobs.rs`), patches the device tree (`src/build/devicetree.rs`) | `src/build/pack.rs:11-33` (ramdisk layout), `src/build/blobs.rs:15,26-42` |
| `crates/image` | Boot-image / sparse / cpio / ext4 / LP format readers (build-time only) | — |
| `kernel/` | 265 patches over Rabbit's published 4.19 tree + `config` / `config.changes`. Release string `4.19.191-r1metal` (`docs/hardware/kernel.md:13`) | `kernel/patches/0002,0009,0022,0023,0116,0121,...` |
| `docs/` | 32 pages of first-party documentation — the best single source of measured facts (`docs/hardware/sound.md`, `device.md`, `docs/firmware/{display,media,system}.md`, `docs/app/{style-guide,interface}.md`) | — |
| `scripts/`, `tools/`, `udev/`, `lima/` | Host build helpers; udev rules for USB gadget access; lima VM config for macOS builds | — |

Architecture: functional-core / imperative-shell split enforced by a test
(`crates/impshell/tests/boundaries.rs`, `docs/architecture.md:7-28`). "A kernel of our own could
replace Linux with only impshell rewritten" (`docs/architecture.md:60`).

**Answer to "impshell = shell/UI framework?" — No.** `impshell` is the effects layer (syscalls,
threads, fds) *and* process 1. The UI framework is `funcore::ui` + `funcore::gfx` (see §6).

---

## 2. Audio

### Stack
- **No audio library.** They drive the ALSA kernel API with raw ioctls: `crates/impshell/src/sound/pcm.rs`
  (PCM streams) and `crates/impshell/src/sound/mixer.rs` (mixer controls), both opening
  `/dev/snd/pcmC0D0p` (playback), `/dev/snd/pcmC0D1c` (capture), `/dev/snd/controlC0`
  (`pcm.rs:10-11`, `mixer.rs:9`). Ioctl numbers asserted against the kernel's layouts
  (`pcm.rs:196-205`, `mixer.rs:121-132`).
- **Card**: card 0 `mt-snd-card` = MediaTek MT6765 AFE + **MT6357 PMIC converters** + **Awinic AW87xxx
  speaker amplifier** at I2C 0x58 bus 0 (`docs/hardware/sound.md:7-11`). Kernel-side, all built in:
  `CONFIG_SND_SOC_AW87XXX=y` (`kernel/config:3260`), `CONFIG_MTK_SND_SOC_CODEC="mt6357"`
  (`kernel/config:3283`), driver patches `0009` (amp profile name "Off"), `0022`/`0023` (drain !=
  underflow, silence fill), `0034/0035/0120/0121` (aw87xxx parser). **No audio DSP, no tunnelled
  playback, no voice wakeup; software codecs only** (`docs/hardware/sound.md:13`).

### Format / rates
- S16_LE, **mono**, fixed rate: playback 48 kHz (recording/playback path uses `aac::RATE = 48_000`,
  `crates/funcore/src/codec/aac/mod.rs:22`; `pcm.rs:104-121` sets exact rate/period/periods).
  Card supports playback 16+48 kHz, capture 16/24/48 kHz; 24 kHz playback refused
  (`docs/hardware/sound.md:25`). Period = 1024 samples = 21 ms (`card.rs:76`).
- Buffering: capture 8 periods (171 ms), playback 4 periods (85 ms) — together exactly the six
  4096-byte blocks of the audio SRAM (`card.rs:78-84`, test `card.rs:350-358`). Calls use 3 periods
  (64 ms) for the speaker (`card.rs:98`).
- `silence_size`/`silence_threshold` set to the kernel's boundary values so the drained ring is not
  reported as underrun (`card.rs:116-131`, `docs/hardware/sound.md:35` — needed because kernel
  patches 0022/0023 fix the stock driver's behavior; **our kernel already has these patches**).

### Init sequence their userspace performs (the part we must replicate)
Per-stream, on the mic/speaker threads (`crates/impshell/src/sound/mod.rs:112-134` capture,
`write_blocks` playback ~`:225-260`; policy in `funcore/src/hw/sound/card.rs:17-37`):

**Speaker ON** (`card.rs:18`): `Lineout_PGAR_GAIN = -2Db`, then `Speaker_Amp_Switch = On`.
**Speaker OFF** (`card.rs:19`): `Speaker_Amp_Switch = Off` (line gain stays).
**Mic ON** (`card.rs:20-26`, in order):
1. `Audio_MIC1_Mode_Select = DCCMODE` (DC-coupled; settles in ~50 ms vs 110 ms for ACCMODE,
   `docs/hardware/sound.md:18`)
2. `Audio_MicSource1_Setting = ADC1` (main mic on AIN0/converter 1 left, `sound.md:11`)
3. `Audio_PGA1_Setting = 24Db` (max preamp; Rabbit's own Android used 12 dB for VR, they measured
   SNR barely improves above 12 dB but chose 24 dB headroom-first, `sound.md:31`)
4. `Audio_ADC_1_Switch = On`
5. `Audio_Preamp1_Switch = IN_ADC1`

**Mic OFF** (`card.rs:27`): `Audio_Preamp1_Switch = OPEN`, then `Audio_ADC_1_Switch = Off`.
Caveat (`sound.md:19`): switch handlers read the value as 64-bit even for enumerations — writes must
zero the upper half (their `mixer.rs:100-105` does exactly that). Also **avoid** side-effect controls
(headphone impedance, IRQ counters, `PMIC_REG_CLEAR`, loopback/SineTable — `sound.md:19`).

### Firmware load
- The AW87xxx driver requests **`aw87xxx_acf.bin`** (850 bytes) — the amp profiles
  (`Music`/`Receiver`/`Off`). Without it the driver retries 41 times, one per second
  (`docs/hardware/wifi.md:56`). r1metal extracts it from stock `super.img → vendor_a → /firmware/`
  at build time (`crates/flasher/src/build/blobs.rs:15,26-42`) and puts it — plus `WMT_SOC.cfg` and
  the WiFi blobs — in the **ramdisk at `/vendor/firmware/`** (`pack.rs:26-31`, `FIRMWARE =
  "vendor/firmware"` in `funcore/src/wifi/wmt.rs:12`). The kernel finds it via
  `firmware_class.path` on the command line (`docs/hardware/wifi.md:46`).
- `Speaker_Amp_Switch = On` makes the codec hook load profile `Music`; `Off` loads `Off`
  (`docs/hardware/sound.md:17`, kernel patch `0009` fixes the profile name case).
- **This is the single most important external dependency for audio**: our ramdisk must carry
  `aw87xxx_acf.bin` (and our cmdline/base boot.img must let the kernel search `/vendor/firmware`).
  Our WiFi already works, so our ramdisk stages `/vendor/firmware` (see
  `github/r1base/work/wifi_power.c:37,83-87` reading the same dir) — **whether `aw87xxx_acf.bin` is
  among the staged files must be verified [M]**.

### Volume / levels
- Two software volume settings (main + interface sounds) as 15-bit fixed gain in 3 dB steps applied
  per block in userspace (`funcore/src/hw/sound/volume.rs`, `docs/firmware/media.md:111`); the
  hardware line gain stays where `-2Db` set it. Measured acoustics in `docs/hardware/sound.md:23-31`.

---

## 3. Display + touch

### Panel (kernel-side, already in our kernel)
- fbdev only: `CONFIG_MTK_FB=y` (`kernel/config:1601`); `CONFIG_DRM` **disabled** in their config
  changes (`kernel/config.changes:333-336`) and `CONFIG_DRM_MEDIATEK` off (`kernel/config:3149`).
  `docs/hardware/kernel.md` table: "the display is fbdev `fb0`, 32 bit, flipped with FBIOPAN_DISPLAY".
- Panel driver `ili9883_boe_mipi_hd` (kernel, from DTB), run at 60 Hz by patch `0002`
  (`docs/hardware/device.md:12`). Panel init has fixed delays and **blocks ~0.6 s on unblank**
  (`docs/firmware/display.md:10`, `docs/hardware/power.md:81`: resume in 49 ms, panel init 599 ms).
- Geometry as the driver reports it: 480x640, **32 bpp XRGB8888** (R@0/G@8/B@16), **3 pages**
  (`yres_virtual` = 1920 lines, `smem_len` = 1920*1920) — test fixture in
  `crates/impshell/src/display/fb.rs:169-201`, page math in `funcore/src/gfx/panel.rs`.
- Flip = `FBIOPAN_DISPLAY` (zero-copy page flip in the overlay engine, `docs/hardware/device.md:30`);
  power = `FBIOBLANK` (`fb.rs:152-161`) which **also powers touch and wheel down/up**
  (`device.md:31`, `display.md:10`).
- **GPU deliberately unused** (PowerVR GE8320, closed userspace only): software rendering costs ~25%
  of one little core at 400 MHz, ~3 mW (`docs/hardware/device.md:34-46`). MDP/scaler also unused
  (`device.md:48-50`).

### Userspace display code (small, borrowable)
- `crates/impshell/src/display/fb.rs` (202 lines): open `/dev/fb0`, `FBIOGET_VSCREENINFO`/
  `FSCREENINFO`, mmap, triple-page ring, `present()` via `FBIOPAN_DISPLAY`, `set_power()` via
  `FBIOBLANK`. This is a clean, dependency-free reference for any fbdev blit UI.
- Backlight: plain leds-class sysfs — write percent→level to `/sys/class/leds/lcd-backlight/brightness`
  with `max_brightness` scaling (`crates/impshell/src/display/backlight.rs:9,22-41`). Policy/state
  machine in `funcore/src/domain/app/light.rs` (light only after first frame is up, `light.rs:53-67`).

### Touch
- Hynitron **CST328** at I2C 0x1a, kernel driver `mtk-tpd`, evdev `event3`; reports
  `ABS_MT_POSITION_X/Y`, `ABS_MT_TRACKING_ID`, `BTN_TOUCH` at ~35 Hz/finger
  (`docs/hardware/device.md:13`). Config: `CONFIG_CONFIG_TOUCHSCREEN_HYNITRON_TS=y`
  (`kernel/config:2376`); robustness patches `0014-0021`, `0116` (ask for CST328 first), `0174/0175`.
- It registers *after* the key devices, so r1metal picks it up via **uevent** hotplug
  (`device.md:13`; app watches uevents, `docs/firmware/system.md:20`).

---

## 4. Input: buttons, wheel, keyboard

### Physical controls (all kernel evdev, already in our kernel)
- **Button**: `KEY_POWER` (116) reported by *two* drivers (`mtk-kpd` and `mtk-pmic-keys`); their
  decoder merges duplicates into one press (`docs/hardware/device.md:14`,
  `docs/firmware/system.md:75`). This is the **PTT button** in r1metal.
- **Wheel**: OCH1970 hall sensor (`drivers/input/touchscreen/och1970.c`, `CONFIG_OCH1970=y`
  `kernel/config:2300`) emits `KEY_UP`(103)/`KEY_DOWN`(108) detents, 50 ms poll, one step per ≥30°
  (`device.md:15`; efficiency patch `0006`). Wheel + button are the *primary* navigation; touch is
  secondary (`docs/app/style-guide.md` §10).
- **PTT semantics**: press = click; held ≥ **382 ms** (`HOLD_TO_TALK_NS = 381_966_011`,
  `funcore/src/ui/mod.rs:88`) = "hold to talk": recording starts *at press-down*, audio since the
  press is sent on release (`docs/app/style-guide.md` §10 controls table; `docs/app/chat.md:15`).
  A press that wakes the device or un-blanks a dark screen talks the same way (`style-guide.md` §10).
- Decoding lives in `funcore/src/input/evdev.rs` (492 lines): raw 24-byte `input_event` records →
  `Event::{PttDown,PttUp,Wheel(i32),TouchAt{x,y},TouchUp}` (`input/mod.rs:27-34`); single-finger
  tracking by `ABS_MT_TRACKING_ID`, `SYN_DROPPED` resync via `EVIOCGKEY` (`evdev.rs:63-199`).
  Opening: list `/dev/input`, accept nodes named `event*`, non-blocking reads, epoll
  (`impshell/src/input/mod.rs:13,46-66,98-118`).

### The keyboard the user praised
- **On-screen QWERTY**, 10 columns × 4 rows (`funcore/src/ui/keys/keyboard.rs:9-10`), layers
  Lower/Upper/Digits/Signs (`keyboard.rs:69-75`), 24-key long-press accent/alternate-character
  offers (`keyboard.rs:21-46`), hold-delete repeats after 400 ms then 100 ms
  (`keyboard.rs:19-20`, `style-guide.md` §6), a **large character preview** pops over the touched
  key (`ui/keys/mod.rs:96-120`), spring animations for row drop-in (`RISING 16/0.8`) and layer
  changes. Icons: shift/backspace/space/done from Material Symbols (`ui/keys/mod.rs:15`).
- Typing happens on **lift** of the finger (`ui/keys/mod.rs:36-40`; "Touch on a key types when the
  finger lifts", `style-guide.md` §10). Secrets show dots with an eye reveal (`ui/edit.rs`,
  `style-guide.md` §7). The same keyboard serves chat, WiFi passwords, passphrase, web/Pokédex
  queries (`docs/app/interface.md:126`).
- There is **no hardware keyboard and no keymap remap** — evdev gives only POWER/UP/DOWN; everything
  else is this on-screen keyboard + wheel + button.

---

## 5. LED / light bar

- **The R1 has no user-visible light bar.** The only LED their userspace drives is the
  **LCD backlight** via leds-class sysfs (`/sys/class/leds/lcd-backlight`,
  `impshell/src/display/backlight.rs:9`). A repo-wide grep for light-bar/notification-LED concepts
  finds nothing.
- The kernel *does* build the MT6370 PMU **camera-flash** LED driver (`CONFIG_MT6370_PMU_BLED=y`,
  `kernel/config:1576`; patch `0179` fixes a probe leak) but r1metal never uses it —
  `docs/hardware/device.md:74` lists "the flashlight drivers" as off for the camera path, and no
  userspace code writes any flash LED node. **[M]** A discrete status LED is therefore possible in
  principle (flash LED via `/sys/class/leds` if the DTB exposes it) but is unverified on this
  hardware and was deliberately left alone by r1metal.
- Practical consequence for the walkie-talkie: "LED feedback" = screen/backlight states (they use an
  animated on-screen robot for exactly this, `docs/app/style-guide.md` §9), not a hardware bar.

---

## 6. UI framework (funcore::ui + funcore::gfx) — what "simple, clean" is made of

- **Technology**: pure software renderer, no toolkit, no GPU. Direct writes into an mmap'd fbdev
  page; triple-buffered ring with `FBIOPAN_DISPLAY` present (`docs/firmware/display.md:7`).
  Two-pass frame: pass 1 lists every drawing with a pixel-key, pass 2 redraws **only changed
  rectangles** (`display.md:13-24`). Frames allocate nothing (enforced by allocation-counting
  tests, `style-guide.md` §1). Drawing thread runs real-time with a CPU-clock floor for heavy
  frames (`display.md:53-57`).
- **Fonts**: PSF2 bitmap fonts — Spleen 12x24 (body) and 16x32 (heading), embedded
  (`funcore/src/gfx/font.rs:16-17`; assets in `crates/funcore/assets/spleen/`). Missing glyphs fall
  back to GNU Unifont bitmaps (`gfx/unifont.rs`, 113,120 drawings), emoji to Noto bitmaps
  (`gfx/emoji.rs`, 1,967). Icons are Material Symbols **SVG paths rasterized to 256-level coverage
  masks** by their own tiny renderer (`gfx/icon.rs`, `gfx/mask.rs`; gate test compares against
  librsvg, `display.md:37`).
- **Color discipline** (`docs/app/style-guide.md` §4): every palette is exactly **three colors on
  black** (interface / content / mark), 16 palettes, contrast-ratio-budgeted; dim steps derived by
  dividing by φ. Emphasis by color, never by glare.
- **Layout philosophy** (§5, §7, §8): one size vocabulary derived from the golden ratio (212/81/31
  px icons, 8 px standard gap); "nothing overlaps"; "one writing per field" — text never shrinks to
  fit, long fields scroll instead; like things have one size; grids are pages of equal cells with a
  fixed count, never reflowed by item count.
- **Motion** (§6): every moving edge is a damped spring stepped at 1 ms; animations end at rest and
  then nothing is drawn; screen transitions per theme.
- **Six interchangeable themes** over one screen tree (`gfx/theme.rs:15`, `ui/screen/tree.rs`):
  Stage (one large icon), **Dial** (default — wheel rolls every list through a center band), Deck
  (cards), Terminal (text menus), Companion (robot-led), Rail (icon rail + pane). For an appliance,
  Dial or Terminal is the closest model: minimal chrome, wheel+button driven.
- **The animated robot** (`style-guide.md` §9, `ui/robot/`) is their "status light": 76 gestures,
  activity poses (listening/speaking/thinking/…), antenna glow where touch does something. Charming,
  but a large body of code — for a walkie-talkie, echo the *state words* (LISTENING / THINKING /
  SPEAKING, §11), not the robot.

---

## 7. AI/backend integration (identify-only — we replace all of it)

- **No Rabbit cloud in r1metal.** All paid AI goes to the owner's **OpenAI key** against
  `https://api.openai.com/v1/{responses,audio/transcriptions,images/edits,models}`
  (`funcore/src/openai/*`, endpoint literals in `openai/request.rs:187`,
  `docs/app/openai.md`). Chat = responses API with function-call "tools"; notes transcribed by
  `gpt-transcribe`; **translator and read-aloud use OpenAI realtime WebSocket sessions at 24 kHz
  PCM both ways**, upsampled to 48 kHz for the speaker (`funcore/src/openai/live.rs:24-27`,
  `docs/app/audio.md` translator §1-3). Signal integration is a full client (their own crypto,
  calls with WebRTC-style ICE/TURN/SRTP/RTP, echo canceller, jitter buffer — `docs/app/calls.md`,
  `funcore/src/hw/sound/{echo,jitter}/`).
- Voice loop shape worth copying *structurally* (not their endpoints): PTT-down starts mic capture
  into a memory file → release hands the file to STT → answer streamed → TTS audio upsampled to
  48 kHz and played through the same speaker path (`docs/app/chat.md:15`,
  `docs/firmware/media.md:107-111`). Their live-session audio format is **PCM 24 kHz mono both
  directions over WebSocket** (`openai/live.rs`) — a good template for our tailnet→Hermes voice
  pipe. Their echo handling for half-duplex-ish situations is a simple gate: while speaker output
  exceeds level 64/32768 (plus 250 ms hold), send silence instead of mic (`docs/app/audio.md`
  translator §4) — far simpler than their full call AEC, and the right model for PTT.
- **Avoid/replace**: OpenAI endpoints, Signal service, Rabbit anything. Our substitute: tailscale →
  Hermes gateway (STT/TTS/LLM on the Mac).

---

## 8. Reuse map

Kernel = `4.19.191-r1metal` (the one we already boot, byte-identical kernel+dtb+cmdline to their
release boot.img — per FINDINGS.md). "Kernel-side" column = evidence the capability is already in
that kernel image.

| Capability | Kernel-side support (evidence) | Userspace pieces to replicate/borrow (file cites) | Effort | Risks / unknowns |
|---|---|---|---|---|
| **Audio-in (mic)** | Built in: mt-snd-card / MT6357 AFE + codec drivers, patches 0022/0023/0033 (`kernel/config:3283`, `docs/hardware/sound.md:7`). Nodes `/dev/snd/pcmC0D1c`, `controlC0` | 5-control mixer sequence + raw ALSA ioctls: borrow `funcore/src/hw/sound/card.rs:20-27` (sequence), `impshell/src/sound/mixer.rs` (ioctl layer, ~130 lines), `pcm.rs` (~240 lines). Simpler alternative: tinyalsa/`tinymix` if staged. 48 kHz mono S16, period 1024, 8 periods | **S** (sequence is a fixed control list; code is small) | **`aw87xxx_acf.bin` must be in our ramdisk `/vendor/firmware`** or amp driver retries 41× and speaker profile `Music` never loads (`docs/hardware/wifi.md:56`, `blobs.rs:15`). Verify our cmdline/kernel firmware search path includes `/vendor/firmware` (wifi.md:46 says `firmware_class.path` — our base boot.img cmdline as parsed shows only `bootopt=…buildvariant=user`; **[L] verify on device via dmesg**). Also: zero upper 32 bits on enum control writes (`sound.md:19`) |
| **Audio-out (speaker)** | Same card; AW87xxx amp driver `CONFIG_SND_SOC_AW87XXX=y` (`kernel/config:3260`), patch 0009 profile-name fix | 2-control sequence `Lineout_PGAR_GAIN=-2Db` → `Speaker_Amp_Switch=On` (`card.rs:18`); playback ring 4×1024 @48 kHz with the `silence_size`=boundary trick (`card.rs:116-131`); software per-block gain optional (`volume.rs`) | **S** | Same firmware-blob dependency. Playback at 24 kHz refused — resample to 48 k in userspace if the Mac sends 24 k (they do exactly this: `hw/sound/resample.rs` Catmull-Rom doubler, or a simple sinc filter `base/resample.rs`) |
| **Display** | fbdev `fb0` 480x640 32bpp, 3 pages, `FBIOPAN_DISPLAY` zero-copy flip; panel `ili9883_boe_mipi_hd` @60 Hz (patch 0002); `CONFIG_MTK_FB=y`, DRM off (`kernel/config:1601`, `config.changes:336`, `device.md:12,30`) | Open/mmap/ioctls: borrow `impshell/src/display/fb.rs` (202 lines, dependency-free). Blank/unblank via `FBIOBLANK` — note it also cuts touch+wheel and unblank costs ~0.6 s (`fb.rs:152-161`, `power.md:81`) | **S** for a status/blit UI; **L** to port their full renderer (`funcore::gfx`+`ui`, tens of thousands of lines, `no_std`) | Page geometry must be read from the driver, not assumed (3 pages here — `panel.rs` validates). Uncached framebuffer memory: never read it back (`display.md:9`) |
| **Touch** | Hynitron CST328 driver built in (`kernel/config:2376`), evdev `mtk-tpd` `event3`, MT protocol A (`device.md:13`) | evdev open + decode: borrow `funcore/src/input/evdev.rs` (tracking-ID single-finger logic) or ~100 lines of plain evdev reading; hotplug via uevent/`mdev -s` (our init already runs mdev) | **S** | Device appears *after* boot init order — must handle late arrival (uevent) (`device.md:13`). `FBIOBLANK` powers the panel down incl. touch |
| **Buttons / PTT** | `mtk-kpd` + `mtk-pmic-keys` → `KEY_POWER` (dup reporters); OCH1970 wheel → `KEY_UP`/`KEY_DOWN` (`device.md:14-15`, `kernel/config:2300`) | Decode + merge duplicates: `evdev.rs:98-109`; PTT hold threshold is *their policy choice* 382 ms (`ui/mod.rs:88`) — for a walkie-talkie, record-from-press / send-on-release is the model to copy (`style-guide.md` §10, `chat.md:15`) | **S** | Both key drivers report the same press — dedupe (they do, `system.md:75`). Wheel detent granularity is coarse by design (30°/step, `device.md:15`) |
| **LED / light bar** | **None exists as a light bar.** Backlight only: `/sys/class/leds/lcd-backlight` (`backlight.rs:9`). MT6370 flash-LED driver built (`kernel/config:1576`) but unused by them (`device.md:74`) | Backlight: write `brightness` scaled by `max_brightness` (`backlight.rs:22-41`) — trivial. On-screen "status light" via UI states instead | **S** (backlight) / **L + unknown** (flash-LED as status light) | Using the camera-flash LED as a status light is unverified on this board (DTB exposure, brightness semantics) — treat as research spike, not plan [L] |
| **Keyboard UI** | n/a (pure userspace) | Their on-screen QWERTY: `funcore/src/ui/keys/*` (layers, accent long-press, large-key preview — §4). For our appliance: either port the *interaction rules* (type-on-lift, 400/100 ms delete repeat, dots+eye for secrets) into our own renderer, or ship a minimal QWERTY over fbdev | **M** (rules re-implementation) / **L** (full port with funcore) | Their keyboard is coupled to the funcore Ui/Pen machinery; borrowing means adopting `no_std` gfx or rewriting. Rules are cheap to copy; pixels are not |
| **Boot/ramdisk glue** | `CONFIG_DEVTMPFS` **off** — userspace must create nodes from `/sys/dev` + uevents (`kernel.md` table, `pid1.rs:85`, `devnodes.rs:44-49`) | Our init already does mknod+mdev (`github/r1base/init/init.sh:30-50`) — equivalent. Add: `/vendor/firmware` blobs, uevent-driven hotplug for late `mtk-tpd` | **S** | Confirm mdev creates `/dev/snd/*`, `/dev/fb0`, `/dev/input/event*` on our image (it should — same kernel/sysfs) [M] |

### Suggested minimal appliance path (not r1metal's stack)
1. **S**: stage `aw87xxx_acf.bin` (+ verify firmware search path) → mixer sequence via
   `tinymix`/tinyalsa or a 100-line C/Python ioctl shim → PTT loop: KEY_POWER down = capture
   48 kHz mono S16 from `pcmC0D1c`, up = stop → stream Opus/PCM over tailnet to Hermes.
2. **S**: fbdev blit status screen (state words LISTENING/THINKING/SPEAKING per their §11 vocabulary)
   + backlight control; `FBIOBLANK` for screen-off with button wake.
3. **M**: on-screen keyboard only if typing is needed on-device (their interaction rules are the
   reference; `style-guide.md` §7 secrets handling is a nice touch).
4. Optional spike [L]: MT6370 flash LED as a PTT/status indicator.

---

## UI notes (what makes their interface "simple, clean" — echo these)

From `docs/app/style-guide.md` (the design law) + `docs/firmware/display.md`:

- **Three colors on black, per palette** (§4): interface / content / mark roles; everything else
  derived by dividing by φ (dim, faint). No gradients, no glare — emphasis is by color step only.
  One named palette per device (default "C amber": `FFE47A`/`FFB000`/`F06A00`).
- **One screen tree, many skins** (§12): all themes present the same `TREE`; a theme is only layout
  + look values. Screens never branch on theme. For an appliance: pick ONE layout (Dial's wheel-rolled
  band, or Terminal's text menus) and never grow chrome.
- **Bar discipline** (§3): top 97 px reserved everywhere; screen name left, one subtitle line
  (state or position `3 of 14`), nothing else ever draws there. State is always one uppercase word:
  `LISTENING`, `THINKING`, `SPEAKING`, `HOLD TO TALK` (§11) — this vocabulary alone gives the
  walkie-talkie its clean status model.
- **Fixed size vocabulary** (§5): powers of φ from a 50 px clock digit; 8 px standard gap; like
  things always the same size. "One writing per field" — text never shrinks; long fields scroll
  (§8). Nothing overlaps; if two things need a spot, one moves (§7).
- **Motion = springs, then silence** (§6): every transition is a damped spring; at rest, nothing is
  drawn. Unchanged screens are not redrawn (keyed display lists, `display.md:13-24`).
- **Interaction model** (§10): wheel + button do everything; touch acts only on lift and only on
  keys/robot. Destructive actions are never one press away (arm-on-first-touch, act-on-second;
  deletes live one level in, last on the page). Nothing is saved until it works. New screens add no
  new controls — they reuse the table.
- **The keyboard** (§4 above): type-on-lift, big preview character over the pressed key, long-press
  for accents/symbols instead of extra layers everywhere, secrets as dots with an eye toggle.

---

## Confidence notes

- Mixer control names/values, rates, buffer sizes, firmware file names: **[H]** — quoted from
  `card.rs`, `pcm.rs`, `sound.md`, `wifi.md`, `blobs.rs`.
- "No light bar exists; backlight is the only LED": **[H]** for r1metal's usage (exhaustive grep +
  docs), **[M]** that no hardware bar exists at all (absence of evidence in this repo only).
- Kernel-side availability of every driver: **[H]** — we boot their exact kernel; configs/patches
  cited per row.
- Whether **our** ramdisk already carries `aw87xxx_acf.bin` and whether the kernel's firmware
  search path covers `/vendor/firmware` under our (byte-identical) cmdline: **[L]** — the base
  boot.img cmdline parsed from `r1-66/prebuilt/r1metal-boot.img` shows only
  `bootopt=64S3,32N2,64N2 buildvariant=user`; `docs/hardware/wifi.md:46` claims
  `firmware_class.path` is on the command line in their release image. **Must be checked on-device
  (dmesg for aw87xxx firmware requests) before audio work** — this is the top risk in the map.
- Flash-LED-as-status-light feasibility: **[L]**, spike only.
