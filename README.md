# Another Mind — English Translation

English fan translation of **Another Mind** (アナザー・マインド), developed and
published by Square for the PlayStation in 1998 (SLPS-01655, Japan).

This repository contains a pre-built xdelta patch and documentation. It
contains no game data. You must supply your own legally obtained Japanese disc.

## What is translated

- All story and conversation text, including the sentence builder used to
  speak to Hitomi.
- Name entry, the notebook (profiles, map, schedule, diary, scrapbook,
  settings, save and load), newspapers, tutorial, chapter cards, location
  bar, memory-card messages and the save title.
- Pictures: signs, letters, notes, screens and credits redrawn in English.
- 17 movies have English subtitles; two more had Japanese text in the picture
  replaced (the logo and a mortuary sign).

## Changes in v1.0

- First public release.
- The warehouse scene where Hitomi is held captive (the Chapter 7 scene) has
  been restored. All 11 lines that had previously been toned down were
  retranslated from the Japanese source. The dialogue is faithful to the
  original; the events, choices and outcomes are unchanged.

See [CHANGELOG.md](CHANGELOG.md) for the full release notes.

## Applying the patch

The patch is against the original Japanese Redump BIN image. Always apply it
to an unpatched copy of that image.

| | File | Size (bytes) | SHA-256 |
|---|---|---:|---|
| Source | `Another Mind (Japan).bin` | 634,633,104 | `5ace8711e6f76d048bf1ae8fb993e875ffba964fb987303a7425b1bb4088c105` |
| Output | `Another Mind (English).bin` | 634,633,104 | `9a69dad25c96860fbae5da986967bac0d0ad8037dd93792ba2dcb2c2fccad5d1` |

Run xdelta3 from a terminal:

```sh
xdelta3 -d -s "Another Mind (Japan).bin" \
  "patch/Another Mind (English).xdelta" \
  "Another Mind (English).bin"
```

Put the included `patch/Another Mind (English).cue` next to the patched BIN,
then load the CUE in a PlayStation emulator (for example DuckStation). The
patch was generated and verified with xdelta3 3.0.11; any VCDIFF/xdelta3
compatible patcher should work.

The [latest release](https://github.com/jadekitten/another-mind-en/releases/latest)
also carries a single zip with the patch, CUE and README.

## Good to know

- Movie speech was transcribed by speech recognition and then translated. A
  few short lines are uncertain (for example "Those days of misery are finally
  over!", "Mr. Narumi!" and "The manuscript!").
- Name readings in the staff credits are best guesses; Japanese names can be
  read in several ways.
- Left in Japanese: the song in the concert movie, calligraphy, and a few
  tiny or half-hidden texts in pictures (a phone book, survey sheets in the
  background, small signs and warning signs in movies).
- Some automated test runs used repeated button presses to move quickly
  through dialogue. This is not representative of normal play.

## Testing

- The patch was applied to the Redump-verified Japanese BIN and reproduced
  the output SHA-256 above exactly.
- The patched disc was booted with DuckStation's headless frontend and with
  Beetle PSX. The warehouse scene was reached via the debug Chapter Menu and
  the restored dialogue was observed in-game.
- The earlier build of this translation was tested in Beetle PSX with
  automated chapter runs (all ten chapters), new games, name entry, saving,
  loading, the notebook, subtitled movies, credits, the debug menu and the
  cheat code.
- Not tested: a complete playthrough from start to finish, every branch and
  ending, the newspaper screen and most scrapbook captions in-game, the
  debug menu's Break Menu, and real PlayStation hardware. Saves made with
  the Japanese version have not been tested.

## Debug menu

The developers' hidden menu can be opened on the title screen: hold
**L1 + R1** and press **Square**. See [docs/DEBUG_CODES.txt](docs/DEBUG_CODES.txt)
for details.

## Repository layout

- `patch/` — xdelta patch and the patched-disc CUE sheet
- `docs/` — debug codes and restoration notes
- `CHANGELOG.md` — release notes
- `SHA256SUMS.txt` — checksums for the files in this repository

Another Mind is © 1998 Square. This is an unofficial fan translation and is
not affiliated with Square or Square Enix.
