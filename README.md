# r1walkie

A **walkie-talkie for [Hermes Agent](https://hermes-agent.nousresearch.com/docs)** on the Rabbit
R1: hold the button, talk; Hermes thinks — on your own hardware — and answers out loud.

This is the *appliance* layer. The clean, general-purpose base it runs on — kernel bring-up,
WiFi, SSH, Tailscale, watchdog, and wireless A/B self-flash — lives in the companion repo
**[r1base](https://github.com/RoelVideler/r1base)**. The base is deliberately
appliance-agnostic so the device stays useful for everything else (the failure mode of tightly
integrated R1 firmware is a device you can't use for anything else).

## Architecture (direction)

- **R1 = thin voice-I/O terminal**: mic capture, speaker playback, push-to-talk button, LED
  status feedback, minimal screen UI. No AI runs on the device.
- **Your Mac = the brain**: STT + TTS via local models (oMLX) and the Hermes Agent gateway,
  reached over **Tailscale only** — tailnet-only binding, nothing exposed to the LAN.
- Pipeline: PTT held → audio streamed → STT → Hermes Agent → TTS → audio played; the LED/screen
  show idle / listening / thinking / speaking / error.

## Versions

Development versions count on the **0.x** line (user decision 2026-12-17); we go to **1.0**
only once the appliance has the full expected functionality, working well. **The UI belongs
to this repo** — the base (r1base) keeps its own independent 4.x line; the two never share
numbers.

| Version | What | State |
|---|---|---|
| **0.1** | **Debug screen** — 12-line live telemetry UI at 5 Hz (battery V/mA, memory, CPU, mic level, accelerometer, gyroscope, button count + vibration feedback, WiFi/SSID, tailnet, SSH, uptime) | **Live on the device.** Code temporarily hosted in r1base's boot image (a base-side debug channel that works without the appliance); ownership moves here when the appliance takes over the UI |
| **0.2** | **Screen power policy** — backlight dims after 3 min idle (level configurable), blanks after 10 min; any button/wheel/touch wakes within ~200 ms; thresholds live-editable in /data/r1distro/power.conf; blanking pauses telemetry rendering (standby = zero spawns) while keeping the wake path alive | **Live on the device** (ships in R1Base v4.12 as a base-side debug-channel feature) |
| **0.3** | **Reserve power mode** — below 50 % battery: slow cores only (cpu0–3 offlined), vibration motor suppressed, camera parked; hysteresis + thresholds configurable in /data/r1distro/power.conf | **Live on the device** (ships in R1Base v4.13; verified on-device) |
| **0.4** | **Network resilience + power controls** — bounded WiFi-recovery ladder (supplicant restart → interface reset → radio power-cycle → slow retry; never auto-reboots), DHCP re-lease on network change, honest tailnet indicator, 5-click shutdown gesture (verified: true power-off), **chglim charge ceiling** (docked-on-computer hold at 80 %, configurable, override for field prep — the cell never soaks at the charger's 4.40 V near 100 %), manual power/reboot in the UI (pending, appliance stage) | **Landed in R1Base v4.14 — live, fault-injection verified 2026-12-19** (F1: killed supplicant healed in 35 s; F2: interface-down healed in ~45 s; no reboots) |

## Status

**v0.1–v0.4 live on the device (debug screen, screen power policy, reserve power mode, network
resilience + charge ceiling); appliance scaffold next.** The base (r1base, currently v4.14) is
feature-complete for networking, remote access and updates; its WiFi-recovery layer now runs on a
bounded state machine (`netmgr` — fault-injection verified 2026-12-19) that replaced the v4.13
watchdog after it froze twice in one day on an unbounded synchronous DHCP call. The r1metal interface inventory
has landed — [docs/research/r1metal-interface-inventory.md](docs/research/r1metal-interface-inventory.md)
— and it de-risks the whole appliance: we already boot r1metal's 4.19.191 kernel, and the
sound card (`mt-snd-card`, `pcmC0D0p`/`pcmC0D1c`) registers on our ramdisk as-is, so the
audio path is userspace work only. Audio there is raw ALSA ioctl (no library), the side
button is natively PTT (KEY_POWER, hold ≥382 ms to record), and there is **no light bar** —
status feedback means backlight or the (built but unused) flash LED.

## Roadmap (draft)

1. **Audio I/O bring-up** — ALSA mic capture + speaker playback on MT6765
2. **PTT button → evdev** — hold-to-talk semantics
3. **Status feedback** — backlight / flash-LED state machine (the R1 has no light bar)
4. **Display init + simple UI** — UX reference: r1metal's interface (simple, clean, great keyboard)
5. **Voice pipeline R1 ↔ Hermes** — streaming protocol over tailnet, latency budget, local-first
6. Base hardening the appliance depends on: service supervision + persistent logging (done), bounded WiFi recovery + honest status indicators + shutdown gesture + pstore panic capture + charge ceiling (**landed in v4.14**, verified)

## Relationship to r1metal

The R1's open firmware [r1metal](https://github.com/nesdeq/r1metal-rabbit-r1-source)
(GPL-2.0) proved the hardware and built an interface we admire. We study it as a **reference
only** — no code is vendored here; anything borrowed stays under r1metal's license in their
repo. Thanks to the r1metal authors.

## License

**GPL-2.0-or-later** (see `LICENSE`). Not affiliated with Rabbit Corp. Modding your R1 can
brick it — your device, your responsibility; keep backups and a known-good slot.