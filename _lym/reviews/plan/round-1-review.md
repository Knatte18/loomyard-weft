---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: webster
    location: _lym/plan/06-farm-results-send.md#Create
    summary: "Card 6's four Create targets (junitFileName, junitFilePath, resultsFileChunks, TestResultsFileChunks) already resolve in internal/farmserve since batch 5 built card 6's farm side, so begin-batch 06 refuses the plan with create-already-exists."
    fix: "In _lym/plan/06-farm-results-send.md, delete the **Create:** section and add its four targets to the top of **Edit:** as plain glyphs: `internal/farmserve#junitFileName`, `internal/farmserve#junitFilePath`, `internal/farmserve#resultsFileChunks`, `internal/farmserve#TestResultsFileChunks` (results_test.go is package farmserve). Add a sentence after the Intent's first line: Batch 5 built this card's farm side to this spec, as the decision record's added entry asks, so this card checks the built code against the spec below and changes only what departs from it. Reword the two lines that describe work as still to come: `runSession` gains -> `runSession` has; `TestRunnerMode` (tier1) widens its subtest -> has its subtest widened; and `covers the send end to end once card 7 relays it` -> `through card 7's relay`. This combined with F2's target change passed `lym loom validate-plan --overlay` with ok: true, against a baseline that reports exactly these four create-already-exists findings."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/08-farm-junit-attempt.md#Uses
    summary: "Card 8 makes a missing or over-cap farm JUnit file a no-verdict attempt and lets a single-invocation junit tier go to the farm, yet internal/gatecli/doc.go:556 (a missing or unreadable file fails the tier) and docs/gate-farm.md:166 (only vstest tiers named as staying on the hub) are not targets, so both go stale."
    fix: "In _lym/plan/08-farm-junit-attempt.md, remove `internal/gatecli/doc.go` from **Uses:** and add a **Extends:** section holding `internal/gatecli/doc.go` and `docs/gate-farm.md`. Add to the Intent: `doc.go`'s pytest paragraph gains that on the farm the file comes back in results chunks, and a farm attempt whose file is missing or over 32 MiB has no verdict and the tier runs again on this machine; `docs/gate-farm.md`'s line on the vstest tiers that stay on the hub's machine gains a `results: junit` tier with more than one invocation. The target change passed `lym loom validate-plan --overlay` together with F1's."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/08-farm-junit-attempt.md#Intent
    summary: "Card 8 says ReceiveResults refuses a gap or over-cap chunk and the file is then incomplete, read as no verdict; but done card 7's contract ends the run on a receiver error (farmlease.go readRun returns outputErr, Run returns false and an error), which runFarmAttempt:558 turns into a fallback with no record, never reaching the incomplete-file noVerdictResult."
    fix: "In _lym/plan/08-farm-junit-attempt.md's Intent, replace `It refuses a chunk whose offset is not the bytes written so far or that passes farmwire.MaxResultsFileBytes, and the file is then incomplete.` with: `A chunk whose offset is not the bytes written so far, or that passes farmwire.MaxResultsFileBytes, marks the file incomplete, and it and every later chunk are dropped; ReceiveResults returns nil for them, so the run still finishes with its result. It returns an error only when writing the file fails, which ends the run as an output error does.` Add to TestFarmResultsFile's rows that ReceiveResults returns nil for the gap and the over-cap chunk."
---

### [BLOCKING] Card 6's Create targets already exist in the tree

**Location:** `_lym/plan/06-farm-results-send.md`, the `**Create:**` section.

**Issue:** The decision record's `Added after Discussion` entry has batch 5 build card 6's farm side early, and commit `0281540f4` did so.
`junitFileName`, `junitFilePath` and `resultsFileChunks` are at `internal/farmserve/runsession.go:31`, `:35` and `:44`.
`TestResultsFileChunks` is at `internal/farmserve/results_test.go:16`.
`.lym/implementer/plan-conflict.md` records the implementer's begin of batch 06 refusing the plan with `create-already-exists` for all four, and a baseline `validate-plan --overlay` reports the same.
The entry asks batch 6 to find card 6 built and check it against its card, so the card stays and its targets become Edit.
I read the built code against the card's Intent: the env entry in `runRequest`, the chunk split, the `sendResults` hook, the `startRun` send and the `TestRunnerMode` and `doc.go` changes all match.

### [MEDIUM] Card 8 leaves two docs it falsifies off its targets

**Location:** `_lym/plan/08-farm-junit-attempt.md`, `**Uses:**`.

**Issue:** `internal/gatecli/doc.go:556` says a missing or unreadable JUnit file fails the tier, and card 8 makes that file's absence on the farm a no-verdict attempt.
`docs/gate-farm.md:166` names only vstest tiers as staying on the hub's machine, and card 8's `farmBar` row adds a multi-invocation junit tier.
Card 8 edits `farmdoc.go` but lists `doc.go` only under Uses and does not name `docs/gate-farm.md`.
The repo-invariants lens raised the `doc.go` half of this too.

### [MEDIUM] Card 8's refused-chunk path contradicts card 7's receiver contract

**Location:** `_lym/plan/08-farm-junit-attempt.md`, the `farmResultsFile.ReceiveResults` paragraph.

**Issue:** Card 7 is done and its `FarmResultsReceiver` doc says an error ends the run.
`FarmLease.readRun` returns `farmRunEnd{outputErr: err}`, and `Run` returns `RunResult{}, false` with the wrapped error (`internal/gateslot/farmlease.go:146-147`).
`runFarmAttempt` maps any error from `lease.Run` to `tierResult{fallback: err.Error()}` (`internal/gatecli/farmattempt.go:558-559`).
A refused chunk therefore ends as a fallback, which says nothing ran and keeps no record, with a cause naming an output write.
It never reaches the incomplete-file `noVerdictResult` the card prescribes.
The gap is reachable: card 7's relay drops a chunk body that does not decode, so later chunks arrive past a gap.

## Rejected

- guard-reach NIT on card 6's `sendResults` nil branch: the nil value is a state the code constructs, since the run-session integration test builds a `runSession` without it, and the field's doc names nil as sending none, so the branch guards a reachable state.
- The forks' note that a pytest tier reaches the farm only under a scoper naming a farm language: this plan takes D3 alone, and the decision record leaves Python's farm language and toolchain to other decisions (D6, D7), so no card here owes it.
