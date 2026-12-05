```yaml
lens: repo-invariants
outcome: reported
```

Lens: repo-invariants. I checked the pending cards, 6 and 8. Cards 1–5 and 7 are done and frozen; I note only where they bear on the pending cards.

**Card 6 — farm-results-send**
- **Card order / its own gate: broken.** Since batch 5 (commit `0281540f4`), all four of its Create targets already exist in the tree, so the card fails its begin gate.
- **Test seams: held.** It adds no field to a shared wire struct (card 5 added `JUnitResults` and pinned it in `TestDecodePairing`). `runSession.sendResults` is a private field that no reflective seam covers. `results_test.go` has one tier, `tiergate.Require(t, 0)`.
- **Doc text: held.** Its `farmserve/doc.go` text has landed (Runs and runner sections). Its change does not falsify `PATTERN-gate-farm`, which governs what goes from the caller to the farm.

**Card 8 — farm-junit-attempt**
- **Card order / its own gate: held.** Everything it Uses exists: `FarmResultsReceiver`, `farmwire.JUnitFileEnv`, `ResultsChunk`, `MaxResultsFileBytes`, `readInvocation`, `noVerdictResult` and `testdata/junit/passed.xml`. The farm side it relies on was built in batch 5.
- **Test seams: held.**
  - It adds no field to a shared struct. `farmResultsFile` and `farmResultsOutput` are private and outside any reflective seam, and it reuses `RunRequest.JUnitResults`.
  - `TestFarmResultsFile` is declared tier0. The card names no file for it; `farmattempt_test.go` is already tier0.
  - The `runAttemptRows` rows are tier1 (`farmattempt_integration_linux_test.go:101`).
- **Doc text: broken.** `internal/gatecli/doc.go` is listed under Uses only, but its pytest paragraph says a missing or unreadable file fails the tier, with no farm exception. Card 8 makes a missing farm file a no-verdict outcome followed by a local rerun.
- **Doc text, `farmdoc.go:107`: held.** Card 8 lists `farmdoc.go` under Edit and its Intent covers that line.
- **Doc text, `PATTERN-gate-farm`: held.** The results file goes from the farm to the hub, not from the caller's files to the farm.

Findings:

1. **BLOCKING · consistency · `_lym/plan/06-farm-results-send.md:3-7`**
   - Summary: card 6 cannot pass its own gate from the state batch 5 left. Its Create targets `plan:internal/farmserve#junitFileName`, `#junitFilePath`, `#resultsFileChunks` and `#TestResultsFileChunks` already resolve.
   - Evidence: `.lym/implementer/plan-conflict.md:4-7` raises `create-already-exists` for all four. The code is at `internal/farmserve/runsession.go:31`, `:35` and `:44`, and `internal/farmserve/results_test.go:16`. The decision record's `Added after Discussion` entry ("Batch 05 builds card 6's farm side") says batch 6 "finds card 6 built, checks it against its card".
   - Fix: move the four from Create to Edit as plain glyphs and reword the ImpactSummary for a card that checks work already built. Card 6 is pending, so it may be edited.

2. **MEDIUM · consistency · `_lym/plan/08-farm-junit-attempt.md:30` (Uses `internal/gatecli/doc.go`)**
   - Summary: card 8 makes `gatecli/doc.go` incomplete without listing it as a target. `doc.go:556` says "A file that is missing or unreadable fails the tier", with no farm exception. After card 8 a farm attempt whose file is missing or over 32 MiB has no verdict and reruns on this machine.
   - Evidence: `internal/gatecli/doc.go:550-556`; card 8 Intent, lines 48-50.
   - Fix: move `internal/gatecli/doc.go` from Uses to Extends on card 8. Its Intent should add a sentence on the farm case, the file sent back in results chunks, a missing or over-cap file having no verdict, and a multi-invocation junit tier staying local.

Outside my lens, for the guard-reach lens and the handler: `farmBar` keeps every tier local when `farmLanguage(cfg.Scoper)` is empty (`farmroute.go:166-167`). `gatecli/doc.go:229` says the python scoper names no farm language. A pytest tier therefore reaches the farm only under a `go` or `dotnet` scoper.

Tool calls:
1. grep of `gatecli/doc.go`, `farmdoc.go` and `pattern/PATTERN-gate-farm.md` for results, farm and junit text, to find doc text card 8 might falsify; the manifest held none of it.
2. Read of the `gatecli/doc.go` spans 218-232 and 548-560, `farmdoc.go` 100-112 and the `farmBar` body, which the manifest named but did not show.
3. grep of `pattern/PATTERN-gate-farm.md` for what travels back from the farm, and of its `PATTERN.md` line, to judge card 6 and card 8 against it.
4. `ls` of `gatecli/testdata/junit`, and the tier lines of the farm attempt tests, to confirm card 8's Uses resolve and its tests' tiers; neither was in the manifest.

No throwaway repositories created.
