---
codex: 1
project: Hardware.Claudia
code: HC
layer: stories
status: living
updated: 2026-11-22
---
<!-- GENERATED from MindAttic.Tickets/data/Tickets.db by `tickets db render`. Do not edit: this file is rewritten from the database; change stories and tickets with the tickets CLI. -->

# Hardware.Claudia — User Stories
> ✅ done (shipped & tested) · 🟡 partial · ⬜ planned. Every ✅ cites the test.

## Priority backlog
_Nothing recorded yet._

## Tickets
> Permanent log of every change and fix — this repo's ticket system. Rows are append-only: never
> delete or reword one; only move its Status (open → closed / wont-do) and fill in Ref. Status is
> a word, not a glyph, so tickets don't count toward the story index. Keep this section last.

| ID | Date | Type | Status | Summary | Ref |
|---|---|---|---|---|---|
| HC-T1 | 2026-11-22 | docs | closed | Start the permanent ticket log in the ticket database | — |
| HC-T2 | 2026-11-22 | docs | closed | 2026-11-22 morning | — |
| HC-T3 | 2026-11-24 | fix | wont-do | Hunt the whole repo for real bugs with no time limit and fix every confirmed one | portfolio reset: generic bughunt sweep; defects found during the hardware build are filed as fix tasks |
| HC-T4 | 2026-11-27 | feature | open | Default-build parts ordered and the WonderEcho taught and verified before the Pi is set up | — |
| HC-T5 | 2026-11-27 | feature | open | The default build's parts are priced, in stock and on hand | — |
| HC-T6 | 2026-11-27 | docs | open | Re-check config/parts.json prices, links and Pi Zero 2 WH stock for the default build, bump pricesAsOf (CLA-LAW-3) and copy the result by hand into the docs/overview.md parts tables | — |
| HC-T7 | 2026-11-27 | chore | open | Owner hands-on: order Pi Zero 2 WH, microSD, power supply, OTG hub, SunFounder USB mic, USB speaker, WonderEcho and jumpers per docs/overview.md Core parts | — |
| HC-T8 | 2026-11-27 | feature | open | The WonderEcho recognises Claudia and its I2C address, result register and learned result ID are confirmed | — |
| HC-T9 | 2026-11-27 | chore | open | Owner hands-on: teach Claudia per docs/overview.md, wire to the Pi, i2cdetect shows 0x34, read register 0x64 after saying Claudia and note the learned result ID and firmware revision | — |
| HC-T10 | 2026-11-27 | docs | open | Put the observed address, register and learned result ID (with firmware revision and verify caveat, CLA-LAW-5) into docs/overview.md Teach the WonderEcho and wonderecho-wake.py defaults if they differ | — |
| HC-T11 | 2026-11-27 | feature | open | The installer runs on a real Pi, the healthcheck is green and Claudia answers out loud from boot | — |
| HC-T12 | 2026-11-27 | feature | open | The installer runs on a real Pi with keys from Vault and the device converses from boot | — |
| HC-T13 | 2026-11-27 | chore | open | Flash Raspberry Pi OS 64-bit (hostname claudia), copy the three Pi scripts, run install-claudia.sh twice (key prompt, then finish) per docs/overview.md Quick start; capture the log and file each installer defect as a fix task under this feature | — |
| HC-T14 | 2026-11-27 | chore | open | Reboot, confirm chatbot.service starts, say Claudia plus a question and get a spoken Claude answer with local Vosk and Piper; note latency and wake reliability | — |
| HC-T15 | 2026-11-27 | feature | open | The as-built hardware row is verified and the BIBLE records the device's Vault integration | — |
| HC-T16 | 2026-11-27 | docs | open | Move BIBLE section 6 Pi installer/healthcheck row to verified with date and evidence, fold first-build corrections into docs/overview.md, regenerate BIBLE.digest.md; codex doctor passes | — |
| HC-T17 | 2026-11-27 | docs | open | docs/BIBLE.md Â§4.1 components omit scripts/claudia_vault.py (Vault push/pull of the Pi .env, CLA-T22) and its test; add it so the canon matches the repo | — |
| HC-T18 | 2026-11-29 | feature | closed | Replace the README-rendered GitHub Page with a marketing brochure (.github/brochure.json, shared Agency generator, MAT-T356) | 4ba1979 |
| HC-T19 | 2026-11-29 | chore | closed | README.md becomes the standard short pointer to the repo's MindAttic docs wiki page; its full content moves to docs/overview.md, the wiki front page (MAT-T355) | — |
| HC-T20 | 2026-11-30 | feature | closed | The written guide, parts catalog and Pi-side software for the default build | built: docs/overview.md, config/, scripts/ |
| HC-T21 | 2026-11-30 | feature | closed | A non-expert can choose, order and assemble the device | built: docs/overview.md, config/parts.json |
| HC-T22 | 2026-11-30 | feature | closed | The guide covers parts, wiring, teaching the WonderEcho, install and troubleshooting, with no soldering | built: docs/overview.md |
| HC-T23 | 2026-11-30 | feature | closed | The catalog lists every part with battery, mic, ASR, TTS, case and smart-home axes | built: config/parts.json configAxes |
| HC-T24 | 2026-11-30 | feature | closed | Install, check and wake | built: scripts/pi |
| HC-T25 | 2026-11-30 | feature | closed | install-claudia.sh provisions the Pi from system setup to start on boot, with local Vosk and Piper defaults | built: scripts/pi/install-claudia.sh, CLA-T12..T18 |
| HC-T26 | 2026-11-30 | feature | closed | healthcheck.sh checks I2C, audio devices, the wake bridge, the network and the Claude API | built: scripts/pi/healthcheck.sh |
| HC-T27 | 2026-11-30 | feature | closed | wonderecho-wake.py polls the WonderEcho result register and signals WAKE to the chatbot | built: scripts/pi/wonderecho-wake.py, CLA-T21 |
| HC-T28 | 2026-11-30 | feature | closed | claudia_vault.py pulls a Pi's .env into MindAttic Vault once and pushes Vault's values back | built: scripts/claudia_vault.py, CLA-T22, CLA-T24 |
| HC-T29 | 2026-11-30 | feature | closed | ElevenLabs TTS and smart-plug plugins load through upstream's plugins folder | built: plugins/elevenlabs-tts, plugins/smart-plugs |
| HC-T30 | 2026-11-30 | feature | open | Every speech and microphone build option verified on the real device | — |
| HC-T31 | 2026-11-30 | feature | open | The reSpeaker array option | — |
| HC-T32 | 2026-11-30 | feature | open | Owner hands-on: build with the reSpeaker array (mic=array); the healthcheck passes and wake-to-answer works across the room; the guide notes any step change | — |
| HC-T33 | 2026-11-30 | feature | open | OpenAI and ElevenLabs options | — |
| HC-T34 | 2026-11-30 | feature | open | With asr=openai and tts=openai the device answers out loud; keys come from Vault; the guide records latency against the local default | — |
| HC-T35 | 2026-11-30 | feature | open | With tts=elevenlabs the plugin speaks Claude's answer; the guide documents the voice setting | — |
| HC-T36 | 2026-11-30 | feature | open | Battery, case and smart-plug options verified, and the finished guide | — |
| HC-T37 | 2026-11-30 | feature | open | The PiSugar 3 option | — |
| HC-T38 | 2026-11-30 | feature | open | Owner hands-on: build with PiSugar 3 (battery=yes); record runtime on a charge in the guide | — |
| HC-T39 | 2026-11-30 | feature | open | FDM and SLA case options | — |
| HC-T40 | 2026-11-30 | feature | open | Owner hands-on: print and fit the case (case=fdm or sla); mic pickup and speaker volume stay usable; the guide links the model | — |
| HC-T41 | 2026-11-30 | feature | open | Kasa, Shelly and Sonoff plug control | — |
| HC-T42 | 2026-11-30 | feature | open | The finished guide, every option verified | — |
| HC-T43 | 2026-11-30 | feature | open | docs/overview.md, BIBLE section 6 and the brochure mark every build option verified with dates; the owner signs off on the finished guide | — |
| HC-T44 | 2026-11-30 | feature | open | Owner hands-on: with smarthome set, asking Claudia to turn on the lamp switches a real plug through the smart-plugs plugin; the guide documents setup per brand | — |
| HC-T45 | 2026-11-30 | feature | open | Claudia's plugins get ANTHROPIC/OPENAI/ELEVENLABS keys from Vault at provisioning; config\env.template carries no keys | — |
