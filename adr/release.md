# Release

Owns MuseScoreLite's build location, gates, signing and publishing.

## MUST
#### Where it is built
- Build upstream's current release branch head using upstream's macOS Qt version from `buildscripts/ci/macos/install_qt.sh`. Why: branch includes shipped code and untagged fixes; QML compiler output requires matching Qt.
- Select `<major>.<minor>` branch from upstream's newest release tag. Why: rebasing spans few commits.
- Check branch head at login and every 15 minutes on development Mac; release each move; switch branches when upstream tags next branch's first release. Why: frequent small rebases keep the fork's commits applying and app current.
- Compile Apple Silicon only on development Mac or owner's second Mac using `release.sh` build-only mode. Why: compile dominates work; no hosted builder costs anything.
- Fetch compiled app to development Mac; sign, notarize, package and publish there only. Why: signing identity and API key stay on 1 Mac.
- Compile incrementally in 1 persistent checkout of the fork's `lite` branch. Why: full compile costs most of an hour; a rebase touches only changed files.

#### Source of truth
- Keep every MuseScoreLite change as commits on the fork's `lite` branch, 1 or a few per feature: debloat, piano playback, flat picker, serve, packaging. Why: per-feature history serves blame and bisect; code tools read real source.
- Rebase `lite` onto each new head of upstream's release branch with `rerere` enabled and its cache kept in the persistent checkout. Why: 3-way merges resolve most upstream moves; a resolved conflict is never resolved twice.
- Mark a rebase conflict `FAILED` and publish nothing; resolve it as an edit to the feature's commit. Why: unattended releases never ship half-merged trees.
- Remove modules through upstream's own CMake options wherever they exist; keep as commits only removals no option reaches. Why: build flags never conflict; deleted files conflict with every upstream edit.
- Gate every line the `lite` commits change, and every file they add, with `lintmax-cpp` (C++ and QML) after each rebase and before compile; red publishes nothing. Why: our code meets the same max-strict gate as every other project; upstream's untouched lines are not ours.
- Judge an upstream file only on the lines `lite` changes: formatters touch only those line ranges; an analyzer finding counts only on a changed line; never reformat or edit an upstream line no feature changes. Why: every edited upstream line conflicts with the next upstream edit to it.
- Refuse a release whose footprint against the upstream base (files and changed lines) grows past the previous release's without a feature commit naming the growth. Why: gate fixes once grew the fork from 416 to 488 changed files with whole-file reformats.
- Gate `mslite`'s own Python and shell with `lintmax-py check` on every push. Why: release scripts publish unattended.
- Export each feature as a `.patch` with `git format-patch` per release for review only. Why: patches read well; editing diffs loses merges.
- Set every changed or retained lean module option and derived option, including QML, explicitly ON or OFF each build. Why: CMake retains cached values when options disappear.
- Point app library search to packaging Mac's Qt and dependencies; re-sign before checks. Why: compile paths are baked in; edited binaries have invalid signatures.

#### Gates, before and after packaging
- Enforce gates below before packaging and again on packaged app. Why: packaging removes Qt parts and can break working builds.

| Gate | Requirement | Reason |
| --- | --- | --- |
| Window | Launch score; refuse main-window load failure in log or another running copy | Missing QML leaves windowless app; running copy takes score |
| QML imports | Refuse relative folder imports absent from CMake lists before compile | Imports resolve only at launch; build passes without window |
| Network | Watch sockets 45 seconds; refuse internet sockets or sampling fewer than once every 2 seconds | Loaded machines miss short requests; app stays offline |
| Export | Require nonempty PDF, measure positions, MIDI, MusicXML and MuseScore file | Disabled formats fail only when pipeline requests them |
| Quit | Refuse quit ignored for 10 seconds in every gate | Only modal dialogs hold quit; reading app opens none |
| Fresh launch | Use empty data folder through `tools/fresh-launch.sh`; refuse extra windows or ignored quit | First launch opens straight onto score |
| Implicit size | Refuse assignments to Column, Row, Grid or Flow implicit size before compile | QML refuses them only at launch |
| Unit tests | On compile Mac, refuse patched-module failures absent from untouched upstream base | Tests without release execution prove nothing |
| Floating panels | Drive every panel; refuse empty content bands and windows beyond visible screen; read every capture for scroll bars or clipped rows | Single-window captures omit position; accessibility misses QML scroll bars |
| QML logs | Refuse `TypeError`, `ReferenceError` or failed assignments in every drive | Absent binding targets leave dead controls in whole-looking windows; logs provide only trace |
| Navigator | Click floating Navigator page; require score-view movement against 2nd capture with no click | Wrong scale paints correctly but sends clicks to wrong pages |

- Run every app check over ssh on owner's second Mac when `MSCORE_CHECK_HOST` names it, using packaged app only. Why: frontmost-only menus and keys take owner's screen; unpackaged app needs local Qt folders.
- Require second Mac's `mslite` clone at releasing commit; refuse any other commit. Why: checks must match release.

#### Codex lanes on the build tree
- Inline hazards below into every lane brief editing the fork's source (`mslite/.build/lite`). Why: lanes read only prompts; each omitted hazard costs a full compile round.

| Hazard | Required instruction |
| --- | --- |
| Test targets | Use C++17; use `find`, never map/set `contains` |
| Test mocks | Override virtual methods only |
| QML positioners | Let Column, Row, Grid and Flow compute implicit size; never assign it |
| QML imports | Name folders compiled by CMake lists |
| Lane execution | Build, run, test and commit on local `lite` only as the sole lane on the build tree; never push |

- Give shared dock changes in `src/framework/dockwindow` whole tree exclusively; drive every floating panel afterward. Why: all 9 panel windows traverse shared code; fixes affect all.

#### Disk image
- Lay out the disk image with dmgbuild (2.0.0, its latest release within 6 months, its repository active and not archived; installed with `uv tool install dmgbuild`), writing the window layout and background without Finder. Why: the packager's Finder AppleScript times out (`-1712`) whenever Finder is busy, failing unattended releases. Rejected: `create-dmg`, which drives Finder over AppleScript too; a longer AppleScript timeout with retries, which fails whenever Finder stays busy.
- Keep upstream's layout: HFS+, UDBZ, icon view, hidden toolbar and status bar, 120 px icons, window (0, 0, 589, 435), the app at (150, 200), the Applications link at (439, 200), the bundled background. Why: the image reads as upstream's.

#### Signing and publishing
- Read owner's Developer ID Application certificate and App Store Connect API key from owner's secrets folder; sign, notarize, then staple ticket. Why: notarized, stapled app opens on all owner's Macs offline.
- Publish only GitHub Release of `1qh/MuseScore`; name, tag and file it by upstream commit's short hash (`MuseScoreLite-<hash>.dmg`). Why: newest upstream commit defines whole version; only 1 download is needed.
- Delete every older release and tag; force-push the rebased `lite` branch. Why: fork tracks newest upstream commit.
- Copy installed sound picks into each pipeline domain through `pipeline-copy.sh`, which writes `playback.mixer.rememberedTrackInputs`. Why: bundle identifiers isolate preferences; missing picks yield silent practice video despite exit 0.
- Publish nothing on patch or gate failure; notify with failing step. Why: unattended releases must never ship half-patched apps.

## NEVER
- Never run sheet pipeline servers from installed app. Cost: macOS file/Launchpad opens reach same-identifier server, leaving owner a windowless Dock icon.
- Never base fork on upstream's `main`. Cost: next version lies thousands of commits away and refactors daily beneath patches.
- Never run pipeline or checks from build-tree app. Cost: next release deletes tree and app during running build.
- Never store signing certificate or API key in fork, `mslite` or hosted builder. Cost: fork is public; credentials stay on 1 Mac.
- Never commit on fork except under owner's git identity. Cost: invented names identify real GitHub users credited with owner's work.
- Never judge Gatekeeper before notarizing. Cost: macOS rejects unnotarized apps, always failing packaging.

## Pitfall
| Mechanism | Required action |
| --- | --- |
| Packager ERR trap exits on failing commands outside conditions; `$?` retry after `hdiutil detach` cannot retry; Spotlight leaves fresh mounts busy | Put detach in `if` condition so first failure retries |
| APFS `cp` clones preserve modification time; restored source looks older than planted object; ninja retains planted binary | Touch restored source through `plant.sh` |
| Built/staged apps carry release identifier; macOS routes double-clicked scores to any registered copy, including old staged builds | Deregister build-tree copies through `release.sh`; stage only under test identifier |
| Quarantined copies get ad hoc signatures; Gatekeeper refuses them | Drop inherited quarantine through `pipeline-copy.sh` |
| 2nd quit while 1st closes score raises save dialog; Command-Q immediately followed by `terminate` falsely reports changed score | Quit once like owner; wait for exit before fallback |
| Engine applies replacement for score-saved sound absent from installed soundfonts; opening must not count as edit | Use metronome probe's saved missing sound to refuse save-on-close builds |
| Deleting model items inside reset or before list-property change announcement leaves delegates reading null and logging TypeError per binding | Hand items to `deleteLater` |
| Moved QML blocks resolve old ids in new scope; notation page's `notationView` already names score paint view | Check scope when moving blocks |
| Intersection before content layout yields empty cursor; refitting empty result stays empty | Retain source rectangle; intersect again on each refit |
| Script-wide private TMPDIR reaches osascript, hiding app menu bar | Set TMPDIR only on app launch |
| System Events exposes frontmost menu bar only; floating panels hide app bar from accessibility until app returns frontmost | Bring app forward before every menu click |
| AppKit activation redraws application menu with app name without changing menu-item title | Set target title through empty title even when already equal |
| Notation matrix uses GUI-scaled units; base paint multiplies scaling back in (2 on Retina); omitted factor halves painting in correctly sized window | Print requested, item, window and painted sizes before sizing edits; half-size painting resembles window refusing shrink |
| Compile Mac link is slow | Return app through `rsync`; only changed files transfer after first copy |
| MuseScore hands file to running copy and exits; concurrent check reads old copy's log | Refuse running copies in window check |
| `install_name_tool` invalidates signature; macOS kills app at launch without log | Re-sign before launch |
| Killed MuseScore marks session unclean; recovery asks restore and ignores supplied score | Quit every check/test through `quit-app.sh`, never `kill` |
| Shell reads running script incrementally; updating compile Mac's `mslite` during `release.sh` splices build | Update only between builds |
| Derived CMake options, including module QML, retain first cached value | Refuse module-on/QML-off builds through `release.sh` |

## Pairs with
- Read `runbook/release.md` for commands.
- Read `lean-build.md` for decisions protected by gates.
