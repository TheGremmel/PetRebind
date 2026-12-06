# PetRebind repository guidance

Scope: TheGremmel/PetRebind, the standalone Fallout 76 contextual pet interaction and healing mod.

- Verify the repository, target branch, HEAD and working-tree status before editing. Inspect the target branch README, development notes and exact compiled widget baseline. Preserve unrelated work.
- Keep PetRebind standalone and small: contextual pet healing and interaction, configurable keys, and native Favorites behavior elsewhere. Do not import unrelated inventory, sorting or UI features.
- Preserve the documented xScal and Address Library dependency boundary. Do not bundle those dependency binaries. Keep the two FrobberWidget component paths and existing user xScal settings intact.
- Preserve `Fallout76/Data/modsdata/petrebind.json` configuration, automatic pet recognition, optional exact pet names and opt-in diagnostics. Preserve native controls when bindings are unsupported or xScal is unavailable, including gamepad controls. Test healthy and injured pets, shared and distinct keys, Favorites outside pet targets, Stimpak variants, and conflicting native keys.
- Preserve the original game widget's unrelated behavior and credit its original Bethesda, Adobe and Scaleform components accurately. Do not claim original game components as original PetRebind work.
- For any on-screen text in the widget, use the native Scaleform GFx ActionScript 3 TextField approach, not manually drawn glyphs. Verify the target movie, attachment, font, sizing and visibility in game before declaring a display proven.
- Keep release packages simple and drag-and-drop with the correct Fallout76-relative paths, configuration and clear installation instructions. Warn about mods replacing the same HUDFrobberWidget.swf. Verify source and compiled archive correspond to the agreed release baseline.
- Distinguish static bytecode/archive checks from actual in-game confirmation. Do not merge, publish a release or deploy implicitly as part of a source change.
