verdict: fixed

## Parent changes

## Fixes

- 96e134c40 — moved the package doc's Red-first verb section from `internal/gatecli/doc.go` into a new `internal/gatecli/redfirstdoc.go`, the way `countersdoc.go` and `farmdoc.go` hold their sections; doc.go drops from 1010 lines to 917, under the 1000-line cap (TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet).
- 110a45236 — dropped the clause "and goes with none of --tier, --upto, --all and --base" from the `lym gate test` long help, which had reached 2022 bytes against the 2000 cap (TestCLIForm_EveryCommand); the `--gate` flag help and the planning refusal still state that exclusion.
- 373c0f747 — joined three doc comment sentences in `internal/landingshed/finalize.go` that had wrapped over two lines each, with their meaning unchanged, the high-risk rule included; the file drops from 1715 lines to 1712, its ratchet entry (TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet).
