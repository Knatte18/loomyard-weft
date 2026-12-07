verdict: fixed

## Parent changes

## Fixes

- `94ffd1613` — fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: the task's `otherAlphabetsHint` grew `internal/planparser/validate.go` to 1478 lines, past its ratchet of 1457; the helper moves unchanged to `internal/planparser/glyphref.go`, beside the other glyph-side helpers, and validate.go is back at 1457 lines. The ratchet test passes in tier 2 and every `internal/planparser` test passes in tier 0.
