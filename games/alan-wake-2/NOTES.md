# Alan Wake 2 Co-op — Technical Notes

- **Target binary:** `AlanWake2.exe` Build `2026.2.3.0` (`FileVersion 0.559.302.8`, `62,304,768` bytes, SHA-256 `0E7A7B5FE05ADA30AC043D96EEB658E934DB96B4783479ADE64495ED428B5904`).
- **Two-world layout:** `g_MainWorld` (`0x397DA68`) and `g_TimelineWorld`; Luau C-API evaluation binds `L->userdata` via `ScopedLuaWorldContext` and compiles/loads chunks with `CompileAndLoadLuau` (`0x246C1C0`).
- **Frozen Luau globals (`L->gt`):** Northlight freezes the global table, so `lua_setfield(L, kLuaPseudoGlobalsIndex, ...)` throws `attempt to modify a readonly table`. `RearmMindPlace()` stores the streaming unit in C++ atomics and pushes `lightuserdata` directly into the Luau stack `TValue` slot (stride `0x18`, `tt = 2`) with RAII `[userdata + 0x18] = unit`.
- **Direct entry from Main Menu:** `TickCampaignFollowAndLoadingLocked` uses `directEntry = (targetW == "gameworld" && (targetEp == "cauldronlake" || !targetJp.empty()))` so Guests boot directly into the Host's jump point rather than trampolining through Cauldron Lake prologue (`jp_000_arrival_at_parking_area`, where Mind Place is story-locked).
- **Zero static TLS:** Both `v1` and `v2` `aw2_coop_core.dll` builds compile with `/Zc:threadSafeInit-` and zero `thread_local` so `hotreload` `waitDrained()` and `DisableThreadLibraryCalls` remain safe.
- **Human mouse aim vs silent QA:** `InstallSilentCursorGuard()` defaults to `false` for normal play and activates `ClipCursor`/`SetCursorPos` no-op guards only when `AW2_COOP_SILENT_WINDOW=1` is set by the automated QA harness.
