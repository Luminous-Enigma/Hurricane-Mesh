# Stubs

What is unwired, unfinished, or fake. Repeated at every milestone (BUILD_PROTOCOL C6).

_Last updated: 2026-12-24 (transports decided, aligned with Cornerstone; still before M1)._

| Stub | State | Blocked on |
|---|---|---|
| Android project | Does not exist yet | M1 |
| `release.yml` signed build | Workflow written, never run. Exits with "STUB: no Android project yet" until `gradlew` exists. | M1, plus the owner adding the `release` environment and its secrets |
| Kotlin `ThemeTokens` | Values copied to `/shared`; Kotlin port not written | M1 |
| Protocol gates A1–A8 and app gates G-* | Not wired; `./gates.sh` runs only the repository gates | M1 (no code to check yet) |
| Transport 1: Meshtastic over Bluetooth | Not started | D-LICENSE |
| Transport 2: phone to phone (Nearby Connections) | Not started | M1 |
| Fail-safe: our copy of Meshtastic's firmware, and loading it onto radios | Not started; how the copy is kept current is chosen when the radio work starts | D-LICENSE, M3 (radio) |
| Map source | Unhosted | D-MAPHOST |
| JEA medical-equipment program link | PENDING [VERIFY] | |
| Duval evacuation zone copy and lookup URL | PENDING [VERIFY] | |
| Radio product list | PENDING | D-PRODUCTS |
| App name | Codename | D-NAME |
| Agent surface (AppFunctions) | Not started. Rules: Cornerstone `docs/AGENT_READY.md` (Agent Contract, gates AG1 to AG9); the shared agent kit isn't built yet | M6 |
| Baseline Rule pieces (Cornerstone `docs/BASELINE_RULE.md`) | None yet: data files with a JSON Schema, CLI, MCP or AppFunctions, agent tests, `SKILL.md`, `AGENTS.md`, version and `CHANGELOG.md` | M1 onward |
| App defaults (Cornerstone `docs/APP_DEFAULTS.md`) | Soul Mark tokens copied to `/shared`; Theme screen, live refresh and pinned settings headers not built | M1 |
