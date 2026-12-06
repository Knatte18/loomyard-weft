verdict: fixed

## Parent changes

## Fixes

- `d1fff0912` fixes `TestWire_EverySeamFilled`: `Landing.Rulings` joins `Landing.DriftVerdict` in the test's `intentionallyNil` map with the same reason, since batten lands no branch and fills neither landing reader.
- `dab3f85a3` fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: the `decision` group's cobra command tree moves unchanged from `internal/loomcli/decision.go` to the new `internal/loomcli/decisioncmd.go`, and the ratchet entry drops from 2314 to 2156; `internal/loomcli/landingdeps.go` rejoins its mid-phrase-wrapped file header (1394 lines); `internal/shedadapters/bouncer.go` joins the two lines the ruling route added to the `ScopeClosed` comment and the closed-scope escalation reason (2412 lines). `lym gate test --tier 2` over `./internal/battencli`, `./cmd/lym`, `./internal/loomcli` and `./internal/shedadapters` passed 5253 tests with 0 failures.
