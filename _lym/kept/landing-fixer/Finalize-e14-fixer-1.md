verdict: fixed

## Parent changes

## Fixes

- `3b989498d` shellguard: keep rows.go within its file-length ratchet — fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/shellguard/rows.go` had 1045 lines against its ratchet of 1044, so `sourceFilePattern`'s doc comment now folds the scratch-file note into the line naming its source types, which brings the file back to 1044 lines.
- `8addc76a8` claudeengine: re-render the settings golden for .py in the shell guard's source files — fixes `TestBuildSettings_MatchesGolden`: the golden was re-rendered through the test's `-update` flag, and the only change is `|py` added to the source-extension alternation in every rendered entry.
