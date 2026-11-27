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
| HC-T5 | 2026-11-27 | feature | open | Catalog is current and the default build (wall power, basic mic, no case or plugs) is ordered | — |
| HC-T6 | 2026-11-27 | docs | open | Re-check config/parts.json prices, links and Pi Zero 2 WH stock for the default build, bump pricesAsOf (CLA-LAW-3) and copy the result by hand into the README parts tables | — |
| HC-T7 | 2026-11-27 | chore | open | Owner hands-on: order Pi Zero 2 WH, microSD, power supply, OTG hub, SunFounder USB mic, USB speaker, WonderEcho and jumpers per README Core parts | — |
| HC-T8 | 2026-11-27 | feature | open | The WonderEcho recognises Claudia and its I2C address, result register and learned result ID are confirmed | — |
| HC-T9 | 2026-11-27 | chore | open | Owner hands-on: teach Claudia per README, wire to the Pi, i2cdetect shows 0x34, read register 0x64 after saying Claudia and note the learned result ID and firmware revision | — |
| HC-T10 | 2026-11-27 | docs | open | Put the observed address, register and learned result ID (with firmware revision and verify caveat, CLA-LAW-5) into README Teach the WonderEcho and wonderecho-wake.py defaults if they differ | — |
| HC-T11 | 2026-11-27 | feature | open | The installer runs on a real Pi, the healthcheck is green and Claudia answers out loud from boot | — |
| HC-T12 | 2026-11-27 | feature | open | install-claudia.sh completes on a real Pi Zero 2 WH and healthcheck.sh shows five green sections | — |
| HC-T13 | 2026-11-27 | chore | open | Flash Raspberry Pi OS 64-bit (hostname claudia), copy the three Pi scripts, run install-claudia.sh twice (key prompt, then finish) per README Quick start; capture the log and file each installer defect as a fix task under this feature | — |
| HC-T14 | 2026-11-27 | chore | open | Reboot, confirm chatbot.service starts, say Claudia plus a question and get a spoken Claude answer with local Vosk and Piper; note latency and wake reliability | — |
| HC-T15 | 2026-11-27 | feature | open | The guide and bible state what was verified on real hardware | — |
| HC-T16 | 2026-11-27 | docs | open | Move BIBLE Â§6 Pi installer/healthcheck row to verified with date and evidence, fold first-build corrections into README, regenerate BIBLE.digest.md; codex doctor passes | — |
| HC-T17 | 2026-11-27 | docs | open | docs/BIBLE.md Â§4.1 components omit scripts/claudia_vault.py (Vault push/pull of the Pi .env, CLA-T22) and its test; add it so the canon matches the repo | — |
