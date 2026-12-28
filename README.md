![Day Night Light — Counter-Strike: Source](Screenshot/night_preview.webp)

<h1 align="center">Day Night Light v2.2.0</h1>

<p align="center">Automatic day and night cycles with server-wide live visual effects and bot flashlights for Counter-Strike: Source.</p>

<p align="center"><b>v2.2.0 · SourcePawn 1.12 · SourceMod 1.12.0.7265 · Metamod:Source 1.12.0-dev+1231</b></p>

Day Night Light automatically switches the server between daytime and nighttime for all connected players without requiring them to reconnect. It combines screen fade, color correction, fog, skybox switching, and optional bot flashlights.

Version **2.2.0** focuses on safer entity-state handling, bot flashlight ownership, fog-controller reassignment, player synchronization, and cleanup when the plugin is unloaded or reloaded.

## What's fixed in v2.2.0

- **Sun state preservation:** tracks the original enabled/disabled state of `env_sun` entities and avoids enabling entities that were originally disabled.
- **Bot flashlight ownership:** tracks flashlight effects enabled by the plugin and avoids clearing effects it did not enable.
- **Fog controller recovery:** improves reassignment of the night fog controller when its entity is recreated, so connected players can receive the current controller.
- **Players joining at night:** applies the current night state to players who connect while nighttime is active.
- **Flashbang interaction:** improves fade cleanup to reduce interference with an active flashbang effect.
- **Schedule edge case:** explicitly handles equal start and end hours in server-clock mode.
- **Dependency cleanup:** removes the optional MultiColors dependency.
- **Plugin cleanup:** improves restoration of modified game state during plugin unload/reload.

## Features

- Automatic day/night cycle by timer or server clock.
- Server-wide transitions without requiring players to reconnect.
- Smooth transitions combining screen fade, color correction, and fog.
- Custom night skyboxes: `2cliff` and `ntdm2_`.
- Nighttime sun toggling with preservation of the daytime map sky.
- Optional automatic bot flashlights at night (requires `mp_flashlight 1`).
- Player-state handling across connection, death, respawn, team changes, and flashbangs.
- Admin overrides and configuration reload.
- Player status command showing the time remaining until the next phase.
- FastDL-ready materials and skybox resources.

## Requirements & compatibility

| Component | Version |
|---|---|
| Game | Counter-Strike: Source (App ID 240, Build ID 27426680) |
| SourceMod | 1.12.0.7265 (SourcePawn 1.12) |
| Metamod:Source | 1.12.0-dev+1231 |

These are the target compatibility versions. The v2.2.0 source has not yet been confirmed by a new SourcePawn compilation or live-server test.

## Installation

### Updating from v2.1

1. Back up your current plugin and `cfg/sourcemod/daycycle.cfg`.
2. Compile the updated `daycycle.sp` with the SourcePawn 1.12 compiler.
3. Replace `addons/sourcemod/plugins/daycycle.smx` with the newly compiled v2.2.0 binary.
4. Keep your existing configuration unless you want to review the available settings.
5. Run `sm plugins reload daycycle` or restart the server.
6. Check the server console for plugin errors.

**Important:** Do not use the v2.1 `.smx` as the v2.2.0 plugin. A new binary must be compiled from the updated source.

### Fresh installation

1. Compile `daycycle.sp` using SourceMod 1.12.
2. Copy the `addons/`, `cfg/`, and `materials/` folders into the server's `cstrike/` directory.
3. Change the map once so clients can download the night skybox and color-correction resources (approximately 1.7 MB).
4. Enable downloads with `sv_allowdownload 1`; FastDL via `sv_downloadurl` is recommended for public servers.
5. Set `mp_flashlight 1` if player and bot flashlights should be available.
6. Review `cfg/sourcemod/daycycle.cfg`.

## Configuration

Main configuration file: `cfg/sourcemod/daycycle.cfg`.

| ConVar | Default | Description |
|---|---:|---|
| `sm_daycycle_enable` | `1` | Enables or disables the day/night system. |
| `sm_daycycle_mode` | `0` | `0` = timer; `1` = server clock. |
| `sm_daycycle_day_minutes` | `10` | Day length in minutes (timer mode). |
| `sm_daycycle_night_minutes` | `5` | Night length in minutes (timer mode). |
| `sm_daycycle_night_from` | `22` | Night start hour (clock mode). |
| `sm_daycycle_night_to` | `6` | Night end hour (clock mode). |
| `sm_daycycle_darkness` | `135` | Screen fade intensity, from 0 to 230. |
| `sm_daycycle_transition` | `30` | Transition duration in seconds. |
| `sm_daycycle_night_sky` | `2cliff` | Night skybox: `2cliff` or `ntdm2_`. |
| `sm_daycycle_colorcorrection` | `1` | Enables bluish night color correction. |
| `sm_daycycle_fog` | `1` | Enables black distance fog at night. |
| `sm_daycycle_fog_density` | `0.75` | Maximum night fog density. |
| `sm_daycycle_fog_end` | `1800` | Fog end distance. |
| `sm_daycycle_announce` | `1` | Announces day/night transitions. |
| `sm_daycycle_announce_every` | `60` | Countdown announcement interval; `0` disables countdown messages. |
| `sm_daycycle_bot_flashlight` | `1` | Enables bot flashlights at night; requires `mp_flashlight 1`. |

## Commands

| Command | Access | Description |
|---|---|---|
| `!daycycle` | All players | Shows the time remaining until night or sunrise. |
| `!night` | Admin | Forces nighttime until automatic mode is restored. |
| `!day` | Admin | Forces daytime until automatic mode is restored. |
| `!daycycle_auto` | Admin | Returns to the automatic schedule. |
| `!daycycle_reload` | Config admin | Reloads `cfg/sourcemod/daycycle.cfg`. |

## Notes

- Clients using `mat_colorcorrection 0` may see nighttime noticeably brighter. As a visual compromise, administrators can try `sm_daycycle_colorcorrection 0` and `sm_daycycle_darkness 190`; this is not an anti-gamma or anti-brightness protection.
- Bots retain their normal vision and target detection at night. Their flashlights help human players spot them and do not change bot vision.
- The first map change after installation allows clients to download the required custom resources.

## Verification status

- Repository documentation and release information: updated for v2.2.0.
- Source/archive review: performed.
- SourcePawn 1.12 compilation of v2.2.0: **not yet performed**.
- Live Counter-Strike: Source server testing: **not yet performed**.

Please report bugs and compatibility issues through the repository's Issues page.

---

**Author:** Maxim Melnikov  
**GitHub:** https://github.com/Maximka1993271

Русская документация: [README_ru.md](README_ru.md).
