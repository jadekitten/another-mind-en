# Warehouse scene restoration

The original English translation had 11 lines in the warehouse scene (the
captive-Hitomi scene) toned down. For this release those lines were
retranslated from the Japanese source script and put back into the rebuilt
disc. The scene's events, choices and outcomes did not change.

The restored dialogue covers the guard's remarks in the scene, including:

- his remarks about her eyes and his imagination
- the request that she "comfort" him
- his comments about her voice
- "fine prey"
- his plans while the boss is away
- his idea of fun in the warehouse, and the bed
- having to finish before the boss returns
- his getting excited

The other text of the translation was not revised for this release. No other
toned-down scenes were identified in the project notes.

## Files affected on the disc

- `PROGDATA/CHAPTERD.ZZZ` contains the scene dialogue.
- The rebuilt English disc also carries a refreshed text dictionary and
  executable so the changed lines fit the game's text engine.

The patch is an xdelta3 VCDIFF against the original Japanese Redump BIN
(`Another Mind (Japan).bin`). Applying it produces the released English BIN
whose SHA-256 is recorded in the README.
