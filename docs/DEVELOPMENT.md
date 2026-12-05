# PetRebind 1.1 development snapshot

This repository records the source modifications recovered from the tested PetRebind 1.1 release, not a newly rebuilt release.

## Source

[`source/HUDFrobberWidget.patch`](../source/HUDFrobberWidget.patch) is the unified diff of the ActionScript exported from the original game widget and the widget packaged in PetRebind 1.1, using JPEXS Free Flash Decompiler 26.6.0 nightly 3744.

Export `HUDFrobberWidget.as` from your matching original Fallout 76 widget. The patch can be applied to that matching decompiled script (e.g. `git apply source/HUDFrobberWidget.patch` from a working directory containing `HUDFrobberWidget.as`, with the patch path adjusted as needed). The original compiled game assets and complete decompiled game source are not included here. Decompiled code is a reference for maintenance, not a guarantee of successful full recompilation or bit-identical SWF generation. No reproducible binary build has been verified for this repository.

## Provenance comparison

- 48 decompiled ActionScript files in each widget.
- 47 unchanged files; only HUDFrobberWidget differs.
- Existing Bethesda, Adobe and Scaleform classes remain in the game-derived widget.
- No added third-party library or PipForge, InventoryZ, Invent-O-Matic or PipScan references were identified in the custom code.
- xScal is an independently installed dependency; the patch calls its public bridge and input functions.
- This is a comparison of the supplied binaries, not a global plagiarism or legal clearance audit.

## Release fingerprints (SHA-256)

| Asset | Hash |
| --- | --- |
| Original widget SWF | `d3f4a7320f8fa1d8851ab715ffe5006c5c78e318b39a899712c153a8751bfe89` |
| PetRebind 1.1 widget SWF | `ab0810249e769657010d166112824ec204517f0f80bb634f4f492d5324b7736e` |
| PetRebind 1.1 BA2 | `e61e4bb7b371d2693d74d2df3c9e295e5869f10f300f397d58db9f1f8bc36a01` |

The Git blob SHA of the exact 36,009-byte source patch is `02e2f19f38c744c9b4e20fc931ebdf3f40d86428`.

## Known maintenance items

The audited version contains a stale diagnostic version label, legacy configuration-key compatibility and internal fallback bindings that differ from the documented F/F configuration. They are preserved to match the tested release. Any cleanup should be a separate tested version.

## Distribution

Upload the existing tested PetRebind 1.1 ZIP to GitHub Releases. The configuration examples in this repository accompany that release; they do not contain the compiled BA2. No changes were made to the tested binary during this audit.
