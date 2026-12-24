# Decisions

Product decisions belong to the owner (BUILD_PROTOCOL D2). An item marked **OPEN** has not
been decided, and code that depends on it does not get written.

| ID | Decision | Status | Notes |
|---|---|---|---|
| D-LICENSE | License for this repository | **OPEN. Blocks M3 (radio).** | `meshtastic/protobufs` is GPL-3.0 (checked 2026-11-08, `LICENSE` file on `master`: GNU GPL v3, 29 June 2007, 674 lines). No LICENSE file is added until the owner decides. No code is generated from the Meshtastic protobufs until then. With Meshtastic as the default transport (D-TRANSPORT), the app itself very likely has to be GPL-3.0. |
| D-TRANSPORT | How messages travel | **Decided by the owner, 2026-12-24** | All three, tried in this order: **1. Meshtastic LoRa radios** (the default: widest reach, works with radios people already own); **2. phone to phone** when no radio is in reach (Google Nearby Connections; no hardware, short range); **3. our own LoRa protocol**, a fail-safe if Meshtastic can't be used (the project stops, changes in a way that breaks us, or changes its license). The board, map and check-ins are the same whichever way a message came, and a message that arrives by two paths shows once. A radio runs one firmware at a time, so transport 3 needs radios flashed with our firmware ahead of time, or hardware that runs both: that choice is open (D-FAILSAFE-HW). |
| D-FAILSAFE-HW | Radios for the fail-safe protocol (transport 3) | OPEN | Some radios kept on our firmware ahead of time, or hardware that can run both. Our firmware is separate from the app, so it can carry its own license. Frequency band rules apply (915 MHz in the US). |
| D-NAME | Final app name | OPEN | "Hurricane Mesh" is a codename. The owner, 2026-12-24: the name should not be about hurricanes; the app is for any time the grid is down (storms, floods, fires, long blackouts). |
| D-A4-SHARED | `/shared` copies are an accepted exception to gate A4 | **Decided by the owner, 2026-11-08** (Going Public checklist, item 6) | See `SHARED_SOURCES.md`. |
| D-PUBLIC | Repository visibility | **Decided: private until the Going Public checklist passes. The owner switches it to public.** | |
| D-TWIN | Plain-text twin on by default | OPEN | Doubles airtime. |
| D-RATE | Rate limit N per X minutes | OPEN | Suggested start: 6 per 10 minutes. |
| D-MAPHOST | Where to host the offline map, and what it costs | OPEN | A 100–500 MB file; bandwidth cost grows with downloads. |
| D-PRODUCTS | Name specific radio products on "Get a radio" | OPEN | |
| D-HISTORY | Local history retention | OPEN | Plan suggests 7 days. |
| D-PRICE | Price | OPEN | |
