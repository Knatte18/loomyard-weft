```yaml
lens: affected-set
outcome: reported
```

Task: affected-set lens. For each pending card (6, 8), I list what its change forces outside the card and which cards cover it.

**Per change: the set found, and the cards that cover it**

Card 6 (farm-results-send). It is already built in commit `0281540f4`.
- `runRequest` sets `farmwire.JUnitFileEnv` in the final env.
  - Read by `TestRunnerMode` `ACommandGetsTheRunsEnvironmentOverTheSentOne`, covered by card 6, and by `internal/farmserve/doc.go` runner section, covered by card 6.
- `runSession.sendResults` and `connection.startRun` send `FrameResultsChunk`.
  - Read by `internal/farmlisten#runRelay`, `socketClient.sendResultsChunk` and `TestSocketWithAFarm`, covered by card 7 (done).
  - Read by `gateslot#FarmLease.readRun`, covered by card 7 (done).
  - Read by `internal/farmserve/doc.go` Runs section, covered by card 6.
- `resultsFileChunks` and `junitFilePath` are read by `TestResultsFileChunks`, covered by card 6.
- The set is complete.

Card 8 (farm-junit-attempt).
- `renderTierCommand` gains `gateWord`.
  - Callers are `tierrun.go:799` (`runCommandStep`), `farmattempt.go:255` (`farmRunRequest`) and `tiers_unix_test.go:57` (`TestRenderTierCommand`), all covered by card 8.
- `farmRunRequest` renders the word and sets `JUnitResults`.
  - Its caller is `farmattempt.go:432` (`runFarmAttempt`), covered by card 8.
  - Its test callers are at `farmattempt_test.go:59`, `:96`, `:110` and `:122` (`TestFarmRunRequest`), covered by card 8.
- `farmBar` keeps a multi-invocation junit tier local, so a single-invocation pytest tier may now go to the farm.
  - Its caller `farmroute.go:212` keeps its behaviour, so no edit is needed there.
  - `farmroute_test.go:82` (`TestFarmBar`) is covered by card 8.
  - `internal/gatecli/farmdoc.go:107` is covered by card 8.
  - `docs/gate-farm.md:166` is **not covered**.
- `runFarmAttempt` adds a no-verdict cause for a missing or incomplete JUnit file.
  - Its own doc comment (`farmattempt.go:416-418`) is covered, since card 8 edits the member.
  - `farmdoc.go:158-166` is covered, since card 8 edits the file.
  - `internal/gatecli/doc.go:550-556` (the pytest paragraph: "A file that is missing or unreadable fails the tier") is **not covered**: card 8 lists `doc.go` only under `Uses`.
  - `farmRerunCause` and `noVerdictResult` are read and unchanged.

**Findings**

1. MEDIUM, consistency, `_lym/plan/08-farm-junit-attempt.md` (Intent / targets).
   Card 8 covers only part of the doc set its farm-routing and no-verdict change affects.
   It edits `farmdoc.go` and the doc comments of the members it edits, but misses two passages.
   - `internal/gatecli/doc.go:556` says "A file that is missing or unreadable fails the tier, and the cause names its path."
     On the farm, after card 8, a missing or over-32 MiB file has no verdict and the tier reruns locally, so this sentence becomes false for farm runs.
     `doc.go` sits under `**Uses:**`, not `**Edit:**`/`**Extends:**`.
   - `docs/gate-farm.md:166` names only the vstest tiers that stay on the hub's machine.
     After card 8, a `results: junit` tier with more than one invocation also stays there, and a single-invocation pytest tier may go to the farm.
   - Evidence: `internal/gatecli/doc.go:550-556`, `docs/gate-farm.md:166`, `_lym/plan/08-farm-junit-attempt.md:19,30,55-57`.
   - Fix: add `internal/gatecli/doc.go` under `**Extends:**` on card 8, with a sentence that a farm attempt with a missing or over-cap file has no verdict.
     Add `docs/gate-farm.md` under `**Extends:**` (or a `Prosa` group), naming the junit multi-invocation bar beside the vstest one.

Outside my lens: `internal/gatecli/farmdoc.go:108` says the hub's `gate.scoper` names the language of farm runs, ".NET under `dotnet` and Go under any other".
No card says which toolchain a pytest farm run carries; I leave that to the handler.

Throwaway repositories created: none.

Tool calls:
1. grep for the callers of `farmBar`/`farmRunRequest` and the vstest/junit lines in the gatecli docs: the manifest held no callers or tests of either.
2. Read of `gatecli/doc.go:549-562`, a grep of `docs/gate-farm.md` and the `PATTERN-gate-farm` background, and `farmdoc.go:100-112`: to see which docs describe the farm-eligible tiers and the missing-file behaviour.
3. grep of `docs/gate-farm.md` for protocol and frame text, the no-verdict text in the gatecli docs, and `docs/gate-farm.md:155-175`: to check for wire-level and no-verdict doc mentions.
4. Read of `gatecli/doc.go:580-592`, `farmdoc.go:158-172` and the `noVerdict` sites in `farmattempt.go`: to check the no-verdict cause passages card 8 extends.
