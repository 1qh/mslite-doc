# Lean build

Owns MuseScoreLite's omissions, retained features and hidden surfaces: playback with piano highlight, sheet pipeline converter, nothing else.

## MUST
#### Switched off through upstream's module options
- Disable modules listed below through upstream options. Why: none serves playback, pipeline or practice video.
- Keep modules listed below. Why: pipeline imports MusicXML, renders PDF and positions, runs extensions, exports MIDI for chord-playback check.

| State | Modules |
| --- | --- |
| Off | Updates, network, cloud, learning, tours, braille, Muse Sounds store and engine, test automation, VST and audio plugin hosts |
| Off | Finder Quick Look extension, translations |
| Off | Guitar Pro, MEI, MNX, BB, BWW, Capella, OVE, MuseData, TablEdit and lyrics import or export |
| On | MusicXML, PDF and MIDI import and export, measure positions, notation, playback, converter, extensions |
| On | Video and audio export |

- Export owner's practice video through `--view-mode practice` with settings below. Why: app elements reproduce playing along, with identical look and sound and no duplicate drawing.

| Element | Setting |
| --- | --- |
| Video | 3840 by 2160, 30 frames per second, HEVC through VideoToolbox, AAC |
| Keyboard | Own view; playback layers light keys |
| Sheet | Line holding playback position above next line in playback order; notation painter; High-contrast Black look; inverted score |
| Cursor | App's own playback cursor |
| Timing | 1 bar count-in; metronome throughout song; last frame held 2 seconds |
| Vocal | Optional stem per `MUSE_VOCAL_MIXES` entry, mixed under the playback at its gain from the score's 1st beat; `patches.md` owns its refusals |

- Encode through upstream encoder using Homebrew ffmpeg in `/opt/homebrew/lib`, resolved by version at run time; bundle none. Why: bundling only enlarges every other app use.
- Remove disabled modules' QML imports, registrations and pages in the disabling change. Why: launch-only import resolution lets builds pass while no window opens.

#### Hidden or removed surfaces
- Land every start and last-score close on score page; reopen last score on launch; omit home page and page tabs. Why: File menu's New, Open and Open Recent cover home functions.
- Keep only About and factory reset in Help; omit cloud save, online publishing, plugins, diagnostics, update check and online help from menus. Why: factory reset recovers broken settings.
- Save locally without asking where. Why: cloud is the only other choice.
- Remove every internet surface and action listed below, including shortcut registrations. Why: offline design excludes internet access; dead controls clutter.

| Surface | Remove |
| --- | --- |
| Mixer | "Get more sounds", "Get more effects" links |
| Actions | Online, cloud, publishing, sharing, help, handbook, accessibility-statement, file-conversion |
| About | Links |
| Preferences | Language-download, welcome-screen, update-check sections; video, MIDI mapping, braille pages |
| Code | Online sounds, cloud save/open, publishing, upload, file-to-score conversion, welcome dialog, first-launch setup, update prompt |

- List installed SoundFonts' presets in 1 flat menu, with large bold, text-fitted headers per font and no automatic choice row. Why: 1 click sets sound.
- Open without welcome dialog, tours or account prompt. Why: owner opens scores and plays.

#### Offline
- Refuse non-local requests in network manager; answer non-local QML requests locally with empty content; open no web links. Why: hidden modules call out at launch; source refusal stops every caller.

#### Look and name
- Apply first-launch appearance below without following system theme. Why: owner prefers these defaults.

| Element | Default |
| --- | --- |
| Theme | High-contrast Black |
| Accent | `#5E5E5E` |
| Text and icons | `#FFFFFF` |
| Border | `#212121` |
| Score | Inverted colours |

- Start score page with sheet alone; hide all toolbars, palettes, instruments, properties panels and status bar; restore through View menu. Why: whole screen reads sheet.

#### Keyboard layers
- Show piano keyboard alone docked atop playback; fit keys to window width and panel to keyboard height; hide on stop only if playback opened it. Why: keys matter during sound; manually opened keyboard stays put.
- Light selected notes in staff colours and owner's notes in their colour, whether playback runs or stops; never use theme grey. Why: grey identifies no part.
- Prioritize sounding-key colours by highest playing layer: owner's live notes, staff 1, staff 2, later staves in order, chord track. Why: owner sees each part's keys and their own playing above all.
- Derive ordered layer colours from Okabe–Ito and Kelly's contrast palettes, retaining high saturation and relative luminance ≥0.2; separate neighbouring hue families. Why: keys read on black and white; neighbouring layers stay distinct.

#### Window and interface
- Merge untitled title bar through Qt expanded client area; remove automatic safe-area padding. Why: title strip repeats score name.
- Title bold left macOS application menu with open score's file name minus extension, or app name without score. Why: untitled window identifies score where eye lands.
- Use system interface font, as upstream does on macOS. Why: owner wants no other font.
- Name app MuseScoreLite with bundle identifier `org.musescore.MuseScoreLite`; store settings and layout per identifier, including copies. Why: official MuseScore, pipeline copy and test copy must not share settings.
- Fill visible screen on first window open; retain standard Window menu with Fill, tiling entries and Full Screen. Why: owner mostly fills screen; menu enables fn+Ctrl+F.
- Omit score tab strip; hide invisible elements and layout marks once per opened score. Why: sheet reads as printed.
- Float every toggleable panel and toolbar except piano keyboard; fit content and constrain to visible screen. Why: sheet keeps window; temporary panels expose all content without growing offscreen.
- Limit mixer tracks to sound picker, volume fader, mute and solo; omit audio effects, aux sends and pan. Why: owner only picks sounds and levels.
- Default piano keyboard to 61 keys. Why: owner's keyboard range gives wider keys at same width.
- Run every command-line mode without Dock icon. Why: pipeline launches many converters.

#### Data
- Keep all app data and default user folders directly in `~/mslite`, separate from other MuseScore copies. Why: shared folders let another MuseScore's saved layout override defaults.
- Reset only named app files: logs, layout, session, recent files, caches, extensions; leave everything else. Why: same folder holds user soundfonts and scores.

#### Bundled resources
- Sound live MIDI keyboard input and clicked keys on playback timeline during playback; default buffer to 128 samples without larger playback reserve. Why: owner plays along; upstream mutes live playback input and buffers about 20 ms ahead.
- Play all tracks, including metronome, only through owner-picked installed soundfonts; silence tracks without picks. Why: owner tries several soundfonts; defaults must not choose.
- Remember picks per staff position regardless of instrument, plus separate metronome and chord track slots, in `~/mslite`; apply where scores save none. Why: owner sets sounds once; every later song, including new scores, opens with them.
- Prefer score-saved picks over remembered picks; silence positions without remembered picks. Why: owner chooses every sound; nothing is guessed.
- Treat engine-applied remembered picks, saved sounds absent from installed soundfonts, output and aux settings during track addition as non-edits. Why: opening scores must never prompt saving on close; remembered sounds apply to every song.
- Silence through silent synthesizer instead of failed lookup. Why: unpicked tracks retain mixer rows without errors or asserts.
- Route picks absent from installed soundfonts straight to silent synthesizer; carry no default or fallback lookup. Why: defaults choose for owner; unbundled defaults add failed lookups and error lines.
- Apply resource policy below and strip debug symbols. Why: owner adds soundfonts; omitted resources serve no retained feature.

| State | Resources |
| --- | --- |
| Omit | Soundfont, translations, plugins folder, test-automation scripts, alternate text fonts |
| Omit | Braille tables, score templates, wallpapers, built-in extensions |
| Keep | Leland, Leland Text, Edwin, FreeSerif, FreeSans, tablature and figured-bass fonts; scores print with them |

## NEVER
- Never disable modules still imported by QML. Cost: app opens no window while build checks pass.
- Never disable pipeline-requested export formats. Cost: pipeline stops at first song after release ships.

## Pitfall
- Check window loading for missing QML modules, including `module "MuseScore.Braille" is not installed`.
- Detect broken score views through window check even when build, command line and pipeline pass.
- Check MIDI export for pipeline chord playback, its only pipeline use.

## Pairs with
- Read `patches.md` for `debloat`, which carries these changes.
- Read `release.md` for gates enforcing these decisions.
