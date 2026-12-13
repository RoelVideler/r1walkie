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

## Status

**Planning — scaffold.** The base (r1base) is feature-complete for networking, remote access and
updates; appliance work starts after base hardening (time sync, service supervision, persistent
logging — tracked in r1base's docs). Research in flight: an inventory of r1metal's hardware
interface layer (audio / display / LED / input / UI) to map what's reusable. Note we already boot
r1metal's 4.19.191 kernel, so most hardware drivers should already be present — the work is
userspace init + config, not driver porting.

## Roadmap (draft)

1. **Audio I/O bring-up** — ALSA mic capture + speaker playback on MT6765
2. **PTT button → evdev** — hold-to-talk semantics
3. **LED status feedback** — light-bar state machine
4. **Display init + simple UI** — UX reference: r1metal's interface (simple, clean, great keyboard)
5. **Voice pipeline R1 ↔ Hermes** — streaming protocol over tailnet, latency budget, local-first
6. Base hardening the appliance depends on (from r1base's backlog): time sync, supervision, logging

## Relationship to r1metal

The R1's open firmware [r1metal](https://github.com/nesdeq/r1metal-rabbit-r1-source)
(GPL-2.0) proved the hardware and built an interface we admire. We study it as a **reference
only** — no code is vendored here; anything borrowed stays under r1metal's license in their
repo. Thanks to the r1metal authors.

## License

**GPL-2.0-or-later** (see `LICENSE`). Not affiliated with Rabbit Corp. Modding your R1 can
brick it — your device, your responsibility; keep backups and a known-good slot.