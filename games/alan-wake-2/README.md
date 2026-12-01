# Alan Wake 2 (2023)

| | |
|---|---|
| Engine | Remedy **Northlight Engine** (x64, DX12, embedded **Luau** scripting, Havok `CharacterController`) |
| Versions tested | Build **2026.2.3.0** (`FileVersion 0.559.302.8`, `AlanWake2.exe` `62,304,768` bytes, SHA-256 `0E7A7B5FE05ADA30AC043D96EEB658E934DB96B4783479ADE64495ED428B5904`). Both players must run this build |
| Projects | [Alan Wake 2 Co-op](https://github.com/Ahmed-Ashraf0ux/alan-wake-2-coop) (public, built with Co-op Anything) |
| QA level | `automated` — two-client local UDP and cross-machine Hyper-V VM over real Steam Spacewar (AppID 480) relay: password gate, Bright Falls Saga + Saga & Dark Place Alan + Alan DLC outfits, `brightfalls -> watery` chapter follow, Mind Place `Tab` roundtrips, `[F10]` mid-game rejoin, `nl_global_fact` + `nl_entity_fact` replication, and Nightingale Boss Arena enemy matching + damage/death sync; full human campaign playthrough not yet completed |
| Last updated | 2026-12-01 |

## Where things stand

Two players can launch via the standalone Steam Co-op client (`AW2-Coop.exe`), connect over Valve Steam Spacewar relay (AppID 480) with an optional session password, follow each other across chapters and realities (`cauldronlake` / `brightfalls` / `watery` / `darkplace` / `darkplace_musical`), see each other's 3D protagonist with synced outfits and smooth Havok locomotion, enter/exit Mind Place independently, and fight synced Taken and bosses.

## Existing work

- **No prior multiplayer mod found** (directory gap checked 2026-10-16 across GitHub, Nexus, and ModDB).
- Foundational RE references used: [praydog/alan-wake-2-mod-loader](https://github.com/praydog/alan-wake-2-mod-loader) and [Havens-Night/AW2-Modding-Documentation](https://github.com/Havens-Night/AW2-Modding-Documentation).

## How the game works (for co-op)

- **No multiplayer networking in retail `AlanWake2.exe`.** All networking is implemented in our hot-reloadable core (`aw2_coop_core.dll`) loaded by `XInput1_4.dll`.
- **Two-world Luau architecture:** `g_MainWorld` and `g_TimelineWorld` run separate Luau VMs (`CreateScriptVM`). `ScopedLuaWorldContext` switches `L->userdata` safely on the main thread when evaluating Luau.
- **Frozen Luau globals:** Northlight freezes `L->gt` (readonly global table), so hooks must never call `lua_setfield` on globals — pass `lightuserdata` directly via Luau C-API `TValue` slots instead.
- **Protagonist & Mind Place streaming:** `cs_saga` (`bf.character_space_player('saga')`) lives inside `gameworld_mind_place` which `mind_place_streamer.binlua` normally keeps `preload`-only outside Mind Place. Redirecting only `self` preloads to `kNlLayerLoadSU` keeps the 3D partner body streamed in physical worlds while leaving Mind Place `Tab` transitions intact.
- **Saves:** Stored in `%LOCALAPPDATA%\Remedy\AlanWake2`; Guest launches redirect `%LOCALAPPDATA%` to an isolated `guest_profile` directory so joining a friend's late-game chapter never clobbers the Guest's solo save.

## What we changed

- **Proxy Loader (`XInput1_4.dll`):** Forwards all 14 XInput exports, bypasses single-instance mutexes and command-line predicates for multi-instance QA, isolates saves, and hosts `coop-anything/tools/hotreload` (`IMAGE_DIRECTORY_ENTRY_TLS == 0`).
- **Steam Spacewar (AppID 480) + Session Security:** Valve SDR relay with `aw2_coop=1` lobby gating, `+connect_lobby` Steam Friends invite support, SHA/FNV session password handshake, and fast-forward snapshot `[F10]` mid-game rejoin.
- **3D Partner & Mind Place Isolation:** Smooth Havok `CharacterController` movement (`0x14217D2B0`), DLC outfit sync, `directEntry` menu-join chapter follow (avoiding Cauldron Lake prologue story-lock), and Mind Place vertical exit recovery (`last_physical_y + 0.65f`).
- **Combat & Story Sync:** Pre-seeded 6,255 `CityHash64` global fact names + `nl_entity_fact` replication (doors, Angel Lamp, Cult Stashes, Nursery Rhymes), Host-authoritative Taken/boss matching, Darkness Shield burn + `bf.inflict_damage` / `GameHealthComponent` sync, and Co-op Second Wind revive (`<= 12%` HP).

## QA

- **Unit & self-tests:** `build\bin\aw2_sync_tests.exe` (`13 passed, 0 failed`), `python tools/aw2_coop_client.py --self-test` (`ALL PASSED`), `IMAGE_DIRECTORY_ENTRY_TLS == (0, 0)` on both `v1` and `v2` core DLLs.
- **Local 2-instance UDP:** `python tools/verify_phase8_features.py` (`ALL PASSED`, 5/5) and `python tools/qa/t14_mindplace_after_follow.py` (`PASSED`).
- **Cross-machine Steam Spacewar (480) Host PC <-> Hyper-V VM:** `python -u tools/run_vm_coop_test.py --transport steam` (`PASSED`, 5/5, 2026-12-01 / 2026-11-28).

## How to play

1. Open and sign in to Steam on both PCs.
2. Download the release from [Alan Wake 2 Co-op](https://github.com/Ahmed-Ashraf0ux/alan-wake-2-coop), extract it, and run `AW2-Coop.exe`.
3. Host selects **HOST** (optional password) -> **HOST & LAUNCH** and shares the Lobby Code (or Steam invite); Guest selects **JOIN**, pastes the Lobby Code -> **JOIN & LAUNCH**.
4. In-game: **`F7`** warps to partner, **`F10`** rejoins if disconnected.

## Known issues

- Full end-to-end human playthrough across all 13 chapters (including every Writer's Room Plot Board / Case Board edge case) has not yet been completed.
- Automated combat verification used Lua damage calls (`bf.inflict_damage`) because Northlight's `nl_input_simulate_press` does not inject mouse clicks on cloaked QA windows.
- RVAs are pinned to Build `2026.2.3.0`; other builds safely disable hooks with a version-mismatch notice.

## Next steps

- Complete a full 2-player human campaign playthrough and record any chapter-specific Plot Board / Case Board / boss grapple edge cases.
- Replace pinned `2026.2.3.0` RVAs with signature scanning for multi-patch resilience.
