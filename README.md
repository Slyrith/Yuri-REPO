<div align="center">

<img width="436" height="472" alt="image" src="https://github.com/user-attachments/assets/57cfaa00-1b64-4499-8e52-eb73a2c47e0d" />

# Yuri - R.E.P.O.

Free R.E.P.O. mod with ESP, player controls, item tools and a customizable in-game menu.

[![Release](https://img.shields.io/github/v/release/Slyrith/Yuri-REPO)](https://github.com/Slyrith/Yuri-REPO/releases)
[![Downloads](https://img.shields.io/github/downloads/Slyrith/Yuri-REPO/total)](https://github.com/Slyrith/Yuri-REPO/releases)

[Download](https://github.com/Slyrith/Yuri-REPO/releases) | [Discord](https://discord.gg/DvP8UxQP3J)

</div>

## Compatibility

**R.E.P.O. v0.5.4 - Steam Build ID 26893562**  
Windows x64, with **BepInEx 5 for Unity Mono** installed separately.

## Installation

1. Install [BepInEx 5 x64](https://docs.bepinex.dev/articles/user_guide/installation/index.html) if needed. Launch the game once, then close it.
2. Download `Yuri-REPO-0.7.3.zip` from [Releases](https://github.com/Slyrith/Yuri-REPO/releases).
3. Extract it into the folder containing `REPO.exe`. The plugin belongs at `BepInEx/plugins/Yuri-REPO/Yuri-REPO.dll`.
4. Start the game, enter a level and press **Insert** to open Yuri, or use your saved menu key.

Close the game before updating. Keep your existing configuration and profile files.

## Features

- **Player:** god mode, infinite stamina, walk/sprint/crouch speed, jump force, extra jumps and self-heal.
- **Protection:** local forced-knockdown and grab-overcharge suppression.
- **ESP:** players, enemies, valuables, equipment, extraction points and truck; boxes, health, values, distances, filters and ranges.
- **Items:** searchable lists with separate value and updating distance columns; duplicate objects remain individually selectable.
- **Entities:** loaded enemy lists and monster setup selection.
- **Travel:** truck, extraction, selected item, crosshair and saved-position destinations.
- **Display:** night vision, FOV, no fog, FPS, radar, compass, crosshair and proximity alerts.
- **Menu:** draggable layout, Ctrl+K feature finder, inline keybinds, click-to-open help and single-player/co-op profiles.

## Host and guest availability

Your own player controls, ESP, item distances, camera and HUD features do **not** require host approval.

**Host-only in this build:**

- Self-respawn.
- Grab-strength, throw-strength and reach multipliers. Independent guest effects remain unverified, so these controls are currently host-enabled.
- Granting or revoking guest world-action approval.

**Host-executed actions that approved guests can request:**

- Bring items and apply valuable prices.
- Bring or defeat selected enemies.
- Spawn loaded enemy setups.
- Standing player teleport.

These requests require compatible Yuri on the host and guest, with explicit host approval. Native ownership and permission checks remain in place.

**Independent guest teleport** uses your own already-tumbling body. Standing guest travel uses the host-assisted route. Destinations need loaded, clear ground.

## Known limits

- Local protection flags do not guarantee immunity to every host-driven damage or forced-state effect.
- ESP only shows objects currently loaded by the game.
- Independent shared grab/throw multipliers, extended guest reach, and guest value synchronization/extraction payout are not fully verified.
- Game updates can change compatibility.

## Support

Report issues through [GitHub Issues](https://github.com/Slyrith/Yuri-REPO/issues) or [Discord](https://discord.gg/DvP8UxQP3J). Include the mod version, game build and what happened.

Yuri is free and unofficial. Game assets belong to their respective owners.
