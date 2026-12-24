# Release runbook

Owns commands turning `mslite` patches into published MuseScoreLite for upstream releases or patch changes.

## Steps
1. Compile on compile Mac with `mslite` beside build tree: `MSCORE_BUILD_ONLY=1 sh mslite/release.sh`.
2. Package on development Mac: `MSCORE_PACKAGE_ONLY=1 MSCORE_APP_FROM=<compile Mac>:muse/mslite/.build/source/applebuild/mscore.app MSCORE_SECRETS=<secrets folder> MSCORE_CHECK_SCORE=<any .mscz> sh mslite/release.sh`.
3. Compile and publish on 1 Mac: `MSCORE_SECRETS=<secrets folder> MSCORE_CHECK_SCORE=<any .mscz> sh mslite/release.sh`.
4. Install release check once per Mac: `sh mslite/schedule.sh <secrets folder> <any .mscz>`.
5. Install released disk image into Applications; create pipeline copy with own bundle identifier: `sh mslite/pipeline-copy.sh <installed .app> <pipeline .app>`.
6. Package without publishing by adding `MSCORE_SKIP_PUBLISH=1` to step 2; find disk image in build tree's `applebuild` folder.
7. Move checks off releasing screen by adding `MSCORE_CHECK_HOST=<second Mac>` and `MSCORE_CHECK_REMOTE_SCORE=<the check score's path there>` to step 2 or 3.

| Step | Behaviour |
| --- | --- |
| 1 | Clone and patch afresh only when patch changes; compile; refuse dead QML imports, positioner implicit-size assignments, unit-test failures outside `mslite/upstream-failing-tests.txt` |
| 2 | Fetch app; run 4 gates on test copy: window, network, export, fresh launch; sign, notarize, staple; rerun gates; publish |
| 2 | Replace disk image and notes when tag's release exists |
| 4 | Install LaunchAgent `org.mslite.auto-release`; run `mslite/auto-release.sh` at login and every 15 minutes (2 network reads; builds only when upstream's release branch head has no release; launchd never overlaps runs); a head that failed is skipped until its line leaves the `FAILED` marker; 1 log per run in `~/Library/Logs/mslite-release` |
| 4 | Release when branch head differs from commit named in current release notes; notify any failure |
| 7 | Copy packaged app to second Mac; run every gate and feature check through `tools/remote-checks.sh` from its `mslite` clone; refuse other commits |
| 7 | Run checks on releasing Mac when remote variables are absent |

## Checks on their own
- Create each check's test copy under `org.musescore.MuseScoreLite.test` using `sh mslite/pipeline-copy.sh <app> <copy> org.musescore.MuseScoreLite.test`.
- Wipe test settings through `tools/test-app.sh`; use empty private home and temp folder to isolate owner's settings, data and running app.
- Run checks below.
- Run `sh mslite/tools/app-checks.sh <app> <score> gates|features` for release gates or feature checks on app copies on executing Mac.

| Command | Behaviour |
| --- | --- |
| `sh mslite/tools/stage-app.sh <compile Mac>:muse/mslite/.build/source/applebuild/mscore.app <staging folder> <Qt folder> <deps folder>` | Stage compile Mac's installed build as runnable local test copy without packaging; never use build-tree app, which lacks QML modules |
| `sh mslite/window-check.sh <mscore> <score>` | Print `ok` or failure |
| `sh mslite/net-check.sh <mscore> <score>` | Print `ok` or failure |
| `sh mslite/export-check.sh <mscore> <score>` | Print `ok` or failure |
| `sh mslite/tools/fresh-launch.sh <mscore> <score>` | Refuse windows beside score or ignored quit |
| `DRIVE_PANELS="Palettes,Layout,Properties,Selection filter,History,Navigator,Timeline,Mixer,Percussion" sh mslite/tools/drive-play.sh <mscore> <score> <folder> [seconds]` | Open named View panels; play score; save every on-screen window; read each capture for scroll bars, clipped rows, empty bands |
| `tools/panel_band.py` | Drive refuses empty content bands beyond 8% of window at right or bottom |
| `tools/onscreen.swift` | Drive refuses windows beyond visible screen |
| `sh mslite/tools/navigator-click.sh <mscore> <score of 2 pages or more> <folder>` | Click Navigator's 2nd page through `tools/click.swift`; require score-view movement against no-click capture |
| `sh mslite/tools/menu-title.sh <mscore> <launches> <score>...` | Read application menu title 4 times per launch; refuse titles differing from score name |
| `python3 -m tools.metronome_pick <mscore> <score>` | Run inside `mslite`; prove saved metronome pick reaches audio engine |
| `python3 -m tools.remember_probe <mscore> <score>` | Run inside `mslite`; prove remembered staff pick reaches audio engine |
| `sh mslite/tools/isolation-check.sh <mscore> <score>` | Prove test launch cannot reach running copy against self-started listener |
| `sh mslite/tools/keyboard-check.sh <mscore> <score> <folder>` | Open keyboard, play, pause; refuse keyboard lost after pause or grey lit keys |
| `sh mslite/tools/practice-check.sh <mscore> <score> <folder>` | Export through `--view-mode practice`; require 3840 by 2160 HEVC, AAC, sound after count-in, clicks within count-in |
| `sh mslite/tools/close-reopen.sh <app> <score>` | Close window through red button; reopen using same data folder |
| `sh mslite/tools/unit-tests.sh <source tree> <test build folder> <Qt folder> <deps folder>` | Build and run patched-module tests on compile Mac |
| `sh mslite/tools/plant.sh` | Plant defect in 1 source line; rebuild 1 target; restore source; provide test mutation control |
| `python3 mslite/tools/palette.py` | Derive key layer colours from luminance, saturation, hue |
| `python3 -m tools.prove` and `python3 -m tools.prove_extension` | Run inside `mslite` with its virtual environment active. Compare served renders and extension runs against fresh launches, layout for layout |
| Sheet pipeline suite in `muse` with `MUSE_MSCORE` naming pipeline copy | Prove app still serves pipeline |
