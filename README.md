# PetRebind 1.1

**Custom pet interaction and healing keys for Fallout 76.**

Use F to interact with healthy pets or heal injured pets, while preserving Favorites elsewhere. Both keys are configurable. No extra menus.

## Requirements

- [xScal 0.5.39](https://www.nexusmods.com/fallout76/mods/4183) or compatible newer version.
- [Address Library](https://www.nexusmods.com/fallout76/mods/4298) matching the game version.

Install these separately.

## Installation

1. Download the release ZIP once it is uploaded under [Releases](https://github.com/TheGremmel/PetRebind/releases).
2. Merge its `Fallout76/` folder into your game directory, beside `Fallout76.exe`.
3. Back up your existing xScal configuration. Merge the two FrobberWidget component paths from the supplied `xscal.ini` into your existing `[Scaleform]` section rather than overwriting custom settings.
4. In `Documents/My Games/Fallout 76/Fallout76Custom.ini`, append `PetRebind.ba2` to the comma-separated `sResourceArchive2List` under `[Archive]`, preserving other entries.
5. Start the game.

Do not combine with PipForge or other mods that replace `HUDFrobberWidget.swf`.

## Configuration

Edit `Fallout76/Data/modsdata/petrebind.json` with the game closed:

```json
{
  "keys.pet_heal": "F",
  "keys.pet_interact": "F",
  "pet_names": [],
  "diagnostics": false
}
```

- Both actions can share F. Healing takes priority for injured pets; interaction then retains its native key.
- Separate bindings are supported.
- Pet names are detected automatically; optionally add exact pet names to the array if recognition fails.
- Enable diagnostics only for troubleshooting.
- English interaction prompts and standard, diluted and super Stimpaks are supported.
- Avoid assigning Heal to E or Interact to R, which can conflict with native controls.
- Unsupported bindings or unavailable xScal fall back to native controls. Gamepad controls remain native.

## Source and credits

PetRebind is a modification of Bethesda's original Fallout 76 HUD widget. Its custom logic was developed for contextual pet interaction and healing, using xScal's public input interface. xScal and Address Library are separate dependencies and are not included as binaries.

The original game widget retains its existing Bethesda, Adobe and Scaleform components. Those components are not claimed as original PetRebind work. See the development notes for the scope of the source comparison and known version 1.1 limitations.

Fallout 76 belongs to Bethesda and its respective rights holders. This is an unofficial modification.
