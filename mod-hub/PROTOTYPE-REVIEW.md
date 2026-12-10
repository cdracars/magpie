# Magpie Mod Hub review

Open `prototype.html` directly in a browser. It contains the official 16-mod snapshot and uses primary-source instructions at upstream commit `8c5f12e951783415bb44b6618812afa58cff4265`. The fork at `2472893c163f6cc626b679f4462f84a91edab796` has 13 entries and is 81 commits behind upstream. The prototype branch starts from upstream so it includes Anti-Rub Y-Carriages, Z Tensioner Pulley Cover, and Improved Magpie Z-Axis.

## What to ship

1. **Make the catalog answer build questions.** Normalize author credit and search over display names, folder names and aliases. Add optional author-reviewed fields for subsystem, required hardware, trade-offs, and companion mods. Keep original README links and derive available CAD formats from actual files. All 16 mods have STEP, while only three also have STL. Keep exact compatibility and version unknown when upstream does not specify them.
2. **Bring the mod and its next action onto the first screen.** Use a compact layout with photos, clear instructions, and a details view for fit and available files. Give a small catalog task shortcuts where the project has real build intent, starting with Ender 3 reuse and the three Z-axis designs. Generate bounded thumbnails. The 16 live hero sources total 11.23 MiB before lazy loading, while the 13 embedded prototype thumbnails are resized to 150 × 120 px.
3. **Align submission with the repository’s rules.** Use the same validation for issue imports and direct PRs. The current validator accepted a mesh-only ZIP and rejected a ZIP containing both STEP and FreeCAD because of extension casing. The form also promises later comment attachments while intake reads only the issue body. Use one checked, deterministic catalog artifact for deployment and sort by Git-backed dates where a date is needed.

The product seat proposed a stock-parts checklist before builders commit to printing. Start with author-confirmed replacements and two build paths, an Ender 3 donor and an independent-Z build. The Sherpa Mini V2 text guide explicitly limits the mod to Revision 1, a detail absent from the card and Markdown guide. Clarify the relationship to the plated Sherpa toolhead before calling the build path complete. Confirm physical fit for combinations like rear-extrusion electronics on the 2040 frame before marking them compatible. [Sherpa text guide](https://github.com/magpie-printer/magpie/blob/8c5f12e951783415bb44b6618812afa58cff4265/Mods/Sherpa%20Mini%20v2%20Extruder%20Mod/Readme.txt) · [Stock plated parts](https://github.com/magpie-printer/magpie/tree/8c5f12e951783415bb44b6618812afa58cff4265/Plated%20Parts)

## Replay

| Journey | Official live hub | Prototype |
| --- | --- | --- |
| Search `BLTouch` or `LGX Lite` | Zero results for both strings. | Finds the intended mount and extruder. LGX details show STEP and FreeCAD, and the exact README path. |
| Find the belt-rub fix | `belt rubbing` finds Anti-Rub Y-Carriages. | Search still finds it. A task shortcut takes one click to scope the list. |
| Reuse Ender 3 parts | `ender 3` finds three mods. The companion relationships and fit caveats are in the READMEs. | One control shows the three candidates. The rear-frame entry labels the two companion mods as the author’s pairings. |
| Choose a Z-axis path | `lead screw` finds two results. Source pages hold the motor counts, bearing constraints and travel trade-offs. | One control compares three systems, including the separate screw and short GT2 loop, the Ender 3 reuse design with about 5–8 mm less travel, and three independent drives. |
| Recover from an overfilter | Empty state tells the visitor no matches were found. | Removing a conflicting subsystem keeps `LGX Lite` and returns the matching extruder. |

At 390 × 844 CSS pixels, the live first instruction action began at 981 px. The prototype action began at 510 px and the second result ended at 754 px. The prototype fit at 320, 390 and 1280 px without horizontal overflow. The live keyboard pass reached the first README in four Tab presses. The prototype provides a skip link and exercised focus changes from its dialog and filter recovery through browser probes. Screen-reader behavior and owner task timing remain unverified. The 90% interaction-reduction hypothesis remains unproven.

## Source checks

- [Official catalog](https://magpie-printer.github.io/magpie/mods.json) and [pinned repository](https://github.com/magpie-printer/magpie/tree/8c5f12e951783415bb44b6618812afa58cff4265)
- [Magpie contribution guide](https://github.com/magpie-printer/magpie/blob/8c5f12e951783415bb44b6618812afa58cff4265/Mods/README.md), [issue intake workflow](https://github.com/magpie-printer/magpie/blob/8c5f12e951783415bb44b6618812afa58cff4265/.github/workflows/mod_submission.yml), and [archive validator](https://github.com/magpie-printer/magpie/blob/8c5f12e951783415bb44b6618812afa58cff4265/.github/scripts/validate_zip.py)
- [Separate lead screw](https://github.com/magpie-printer/magpie/blob/8c5f12e951783415bb44b6618812afa58cff4265/Mods/Z-Axis%20Lead%20Screw%20Mod/README.md), [Improved Z-axis](https://github.com/magpie-printer/magpie/blob/8c5f12e951783415bb44b6618812afa58cff4265/Mods/magpie-mod-z-axis/README.md), and [Independent Z motors](https://github.com/magpie-printer/magpie/blob/8c5f12e951783415bb44b6618812afa58cff4265/Mods/Independent%20Z-Motors/readme.md)
