# Patches

Owns MuseScoreLite's additions to upstream MuseScore: feature commits on the fork's `lite` branch over upstream's current release branch head.

## MUST
#### The feature set
- Keep every addition as 1 or a few commits per feature on `lite`, in the order below; `release.md` owns rebasing, gating and publishing. Why: per-feature history rebases with 3-way merges and serves blame and bisect.
- Carry exactly the features below. Why: each fills an upstream gap; nothing else differs.
- Fold a fix into the feature commit it belongs to. Why: each feature stays 1 reviewable unit across rebases.
- Drop a feature once upstream ships it. Why: duplicates conflict at the next rebase.

#### What each feature does
| Order | Feature | Content | Reason |
| --- | --- | --- | --- |
| 1 | `serve` | Persistent `--serve` mode; 1 JSON job per stdin line (`{"id","job","extension","style"}`); answers `<id> ok` or `<id> failed <reason>` | Sheet pipeline pools converters instead of launching per render |
| 1 | `serve` | All command-line modes (`--serve`, `-o`, `-j`) run as macOS background processes without Dock icons or menu bar | Converter pool otherwise fills Dock with windowless icons |
| 2 | `piano-playback` | Keyboard panel lights sounding playback notes; upstream pull request 34351 fitted to release | Owner reads playback on keyboard |
| 3 | `packaging` | macOS packager signs with owner's Developer ID; notarizes with App Store Connect API key; skips unbuilt Quick Look extension; drops unloaded Qt parts; judges Gatekeeper after notarizing and stapling | Upstream packager targets its own CI and accounts |
| 4 | `flat-picker` | Mixer sound slot: 1 row per SoundFont preset; non-clickable font headers; fonts by lowest bank; presets by (bank, program), never name | 1 click picks any sound without hover; shaped for upstream proposal |
| 4 | `flat-picker` | Focus search on open; scroll to checked current preset; Enter picks first match; search retains headers and bare names | Same picker behaviour during search |
| 5 | `debloat` | 31 areas: build options passing through, hidden/removed surfaces, blocked network, theme, name, bundled resources; details in `lean-build.md` | Lean offline app |
| 6 | `vocal export` | Practice-video export mixes a vocal stem per `MUSE_VOCAL_MIXES` entry (stem, gain, score); refuses a missing stem, missing or invalid gain, invalid score root, missing entry and a set-but-empty variable; tested by `tools/tests/vocal_mix_test.py` against the built app | Practice videos carry the singer's own voice; muse's `practice.vocal_entries` writes the entries |

## NEVER
- Never keep a second working branch beside `lite`. Cost: split work drifts and hides the shipping branch.
- Never write the fork's `main`. Cost: `lite` is the shipping branch; a second writer forks history.
- Never release a rebase with a conflict. Cost: half-merged app looks like ours but lacks features.

## Pairs with
- Read `lean-build.md` for `debloat` content.
- Read `release.md` for rebase, gate and publishing.
