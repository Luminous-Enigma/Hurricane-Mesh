# Decisions

Product decisions belong to the owner (BUILD_PROTOCOL D2). An item marked **OPEN** has not
been decided, and code that depends on it does not get written.

| ID | Decision | Status | Notes |
|---|---|---|---|
| D-LICENSE | License for this repository | **OPEN. Blocks M3 (radio).** | `meshtastic/protobufs` is GPL-3.0 (checked 2026-11-08, `LICENSE` file on `master`: GNU GPL v3, 29 June 2007, 674 lines). No LICENSE file is added until the owner decides. No code is generated from the Meshtastic protobufs until then. With Meshtastic as the default transport (D-TRANSPORT), the app itself very likely has to be GPL-3.0. |
| D-TRANSPORT | How messages travel | **Decided by the owner, 2026-12-24** | All three, tried in this order: **1. Meshtastic LoRa radios** (the default: widest reach, works with radios people already own); **2. phone to phone** when no radio is in reach (Google Nearby Connections; no hardware, short range); **3. the fail-safe**: our own copy of Meshtastic's firmware, kept in this project and loaded onto radios if Meshtastic itself can't be used (see D-FAILSAFE). The board, map and check-ins are the same whichever way a message came, and a message that arrives by two paths shows once. |
| D-FAILSAFE | The fail-safe for the radios | **Decided by the owner, 2026-12-24** | Our own copy of Meshtastic's firmware (it is open source, GPL-3.0), kept in our code and loaded onto radios if needed: if the Meshtastic project stops, or changes in a way that breaks us or its license. Radios already running Meshtastic keep working whatever happens to the project, so this is a long-term safeguard, not something needed mid-outage. Loading it is an ordinary firmware update, done on a normal day with power on, and our copy still talks to radios that never updated. The copy keeps Meshtastic's GPL-3.0 license and notices. How the copy is kept and kept current is an implementation choice for when the radio work starts (STUBS). |
| D-NAME | Final app name | OPEN | "Hurricane Mesh" is a codename. The owner, 2026-12-24: the name should not be about hurricanes; the app is for any time the grid is down (storms, floods, fires, long blackouts). |
| D-A4-SHARED | `/shared` copies are an accepted exception to gate A4 | **Decided by the owner, 2026-11-08** (Going Public checklist, item 6) | See `SHARED_SOURCES.md`. |
| D-PUBLIC | Repository visibility | **Decided: private until the Going Public checklist passes. The owner switches it to public.** | |
| D-TWIN | Plain-text twin on by default | OPEN | Doubles airtime. |
| D-RATE | Rate limit N per X minutes | OPEN | Suggested start: 6 per 10 minutes. |
| D-MAPHOST | Where to host the offline map, and what it costs | OPEN | A 100–500 MB file; bandwidth cost grows with downloads. |
| D-PRODUCTS | Name specific radio products on "Get a radio" | OPEN | |
| D-HISTORY | Local history retention | OPEN | Plan suggests 7 days. |
| D-PRICE | Price | OPEN | |
