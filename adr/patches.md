# Patches

Owns MuseScoreLite's additions to upstream MuseScore: patches applied to current release branch head.

## MUST
#### The patch set
- Keep upstream release branch head plus 1 patch file per need in `mslite`, applied in order by `release.sh`. Why: patches rebase onto upstream fixes; diverged branches drift.
- Treat `mslite` patch files as source and fork's only branch, `main`, as generated output. Why: `release.sh` re-clones upstream, applies patches and overwrites branch commits.
- Edit clean checkout, then regenerate patch with `git diff` against preceding commit. Why: next release applies patch file.
- Carry exactly the ordered patches below. Why: each fills an upstream gap; nothing else differs.
- Drop patches as upstream ships their changes. Why: duplicates conflict at next release.

#### What each patch does
| Order | Patch | Content | Reason |
| --- | --- | --- | --- |
| 1 | `serve` | Persistent `--serve` mode; 1 JSON job per stdin line (`{"id","job","extension","style"}`); answers `<id> ok` or `<id> failed <reason>` | Sheet pipeline pools converters instead of launching per render |
| 1 | `serve` | All command-line modes (`--serve`, `-o`, `-j`) run as macOS background processes without Dock icons or menu bar | Converter pool otherwise fills Dock with windowless icons |
| 2 | `piano-playback` | Keyboard panel lights sounding playback notes; upstream pull request 34351 fitted to release | Owner reads playback on keyboard |
| 3 | `packaging` | macOS packager signs with owner's Developer ID; notarizes with App Store Connect API key; skips unbuilt Quick Look extension; drops unloaded Qt parts; judges Gatekeeper after notarizing and stapling | Upstream packager targets its own CI and accounts |
| 4 | `flat-picker` | Mixer sound slot: 1 row per SoundFont preset; non-clickable font headers; fonts by lowest bank; presets by (bank, program), never name | 1 click picks any sound without hover; shaped for upstream proposal |
| 4 | `flat-picker` | Focus search on open; scroll to checked current preset; Enter picks first match; search retains headers and bare names | Same picker behaviour during search |
| 5 | `debloat` | App changes: build options passing through, hidden/removed surfaces, blocked network, theme, name, bundled resources; details in `lean-build.md` | 1 patch holds all lean changes for rebasing |

## NEVER
- Never keep a second fork branch. Cost: split work drifts and hides shipping branch.
- Never commit manually on fork's `main`. Cost: next release overwrites it.
- Never release unless all patches apply cleanly. Cost: half-patched app looks like ours but lacks features.

## Pairs with
- Read `lean-build.md` for `debloat` content.
- Read `release.md` for patch-to-published-app process.
