Day Cycle v2.0 — Automatic Day & Night for Counter-Strike: Source

A SourceMod plugin for Counter-Strike: Source that brings smooth, server-wide day and night cycles without requiring players to reconnect. Unlike legacy lighting tweaks that rely on map-load rebuilds, Day Cycle v2.0 applies live visual layers so transitions happen in real time.

--- Features ---
* Automatic cycle by timer or real server clock
* Instant, reconnect-free application for all connected players
* Smooth transitions combining screen fade, color correction, and fog
* Custom night skyboxes (2cliff and ntdm2_) with sun toggling
* HUD-safe handling across death, respawn, team changes, and flashbangs
* Admin overrides and live config reload (!night, !day, !daycycle_auto, !daycycle_reload)
* Player status command (!daycycle) showing time until the next phase
* FastDL-friendly asset layout (.bz2 support for materials/correction and skyboxes)

--- Requirements & Compatibility ---
* Game: Counter-Strike: Source (App ID 240, Build ID 27426680)
* SourceMod: 1.12.0.7265
* Metamod:Source: 1.12.0-dev+1231
* SourcePawn API: v1 = 5, v2 = 16

--- Installation ---
1. Remove any legacy daycycle.smx and daycycle.cfg files.
2. Copy addons/, cfg/, and materials/ into cstrike/.
3. Change the map once so clients download the skybox and color correction files (~1.7 MB).
4. Verify sv_allowdownload 1 and your FastDL setup.
5. Trigger !night or !day to test, or let the schedule run.

--- Configuration (cfg/sourcemod/daycycle.cfg) ---
sm_daycycle_mode 0            - 0 = timer (10 min day, 5 min night), 1 = server clock (night 22-6)
sm_daycycle_darkness 135      - Screen fade intensity (0-230)
sm_daycycle_transition 30     - Transition duration in seconds
sm_daycycle_night_sky "2cliff"- Night skybox (2cliff or ntdm2_)
sm_daycycle_colorcorrection 1 - Bluish night color correction
sm_daycycle_fog 1             - Black distance fog during night

--- Commands ---
!daycycle        [All]            Time remaining until night or sunrise
!night           [Admin]          Force night immediately
!day             [Admin]          Force day immediately
!daycycle_auto   [Admin]          Return to the automatic schedule
!daycycle_reload [Admin (config)] Reload daycycle.cfg

--- Notes ---
* Bots track targets in the dark the same way as during the day (engine limitation).
* Clients who disable color correction locally will see roughly 3x brighter nights.
* Verified on CS:S build 27426680 with SourceMod 1.12.0.7265 and Metamod:Source 1.12.0-dev+1231.

Feedback and bug reports are welcome!
