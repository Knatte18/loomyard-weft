---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmroute.go:403
    summary: "A finalize run whose rerun on a peer passes, but with farm-skipped tests that cannot be selected, fails as a code failure though this machine could run it."
    fix: "In runFarm's `switch` under `after != nil`, add a case after the `result.noVerdict != \"\" || e.ctx.Err() != nil` case and before `default`: when `cause != \"\"`, `result.record.ExitCode == 0` and `!e.noLocalCandidate()`, leave `cause` as it is. A passing result's only cause is its unmovable skips, since failedOnShortage and a no-verdict result both need a nonzero exit code. The run then falls through to the bottom of runFarm, where `failedRun` is empty, so it takes the rerunAfterFarm path on this machine, as a first attempt with such skips does. Kept-off rows and farm-pinned calls keep failing, since noLocalCandidate is true for them. Update runFarm's doc comment, which says that a rerun on a peer fails with such skips since no run on this machine follows it: limit that to a run that never moves to this machine, and add this case beside the farm fault exception."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/gatecli/farmroute_integration_linux_test.go:426
    summary: "No test covers a farm lost in the middle of a finalize run with no peer left: rerunOnPeer's way to rerunHere, the case the task was filed for, is never reached."
    fix: "Add a row to fallbackCases, run by TestFallbacksOverAScriptedFarm, and no new test function. Give fallbackCase a bool such as `farmLost`, which says the farm is gone once its first run has ended. In runFallbackCase, let the scripted leaser's `farm` func return `errors.New(\"no farm is connected to the farm listener\")` when `tt.farmLost && leaser.ran`. The row sets finalize, farmLost and an endedLease whose result has a Refusal. It wants one local attempt, the records no-verdict then passed, the placements farm then local, and a line holding \"is rerun on this machine, not the farm: the farm is gone or takes no run, after a wait of 0s for a peer\". The `tt.finalize` block sets farmAttempts to 2, so keep it at 1 for this row, since only one farm attempt starts. The row has not been run: check that it fails when rerunOnPeer's `!e.noLocalCandidate()` branch is removed."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmroute.go:437
    summary: "When a finalize run goes here after two farm attempts, the farm skips of the first attempt are dropped, so the closing farm-skips line can miss tests that ran nowhere."
    fix: "Where runFarm builds `rerun`, use `after.farmSkips` in place of `result.farmSkips` when `after` is not nil and `after.farmSkips` is the longer of the two. rerunAfterFarm then counts them as run here, or as run nowhere when the local slots, the build or the attempt is refused. This follows the rule carryFarmSkips holds for the other ends of a rerun. No test is needed."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/gatecli/farmchoice.go:924
    summary: "A finalize call under beam.gate_host auto that moves its wait to a farm's free slots prints \"since the call's host is farm-first\", which is false for it."
    fix: "In moveLine's `choice.FarmFirst` branch, replace the closing \"since the call's host is %s\" and its beamsetting.GateHostFarmFirst argument with a reason that holds for both, such as \"since the call prefers the farm\". A search of internal, cmd, docs and contracts found no test or doc that asserts the old text. Keep the beamsetting import, which the file uses elsewhere."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:668
    summary: "The passage \"Every other call waits for a release\" up to farmcore.ReleaseWait and then fails is now false for a finalize call under auto or farm-first."
    fix: "Limit the paragraph to a call that waits on peers alone: one placed by `--host farm` or `beam.gate_host: farm`, or of a language row this machine keeps off. Add one sentence saying that a farm-first call, and a `--gate finalize` call under `auto`, waits at most two minutes for the release and then runs on the sender's machine."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:1029
    summary: "The crash-repeat sentence says the repeat stays on the same farm machine only for a call that keeps off the hub's machine, but a finalize call that prefers the farm repeats there too."
    fix: "Extend the sentence \"The repeat goes to another host, or to the same farm machine when the call keeps off the hub's machine and no other peer is up\" to name a `--gate finalize` call that prefers the farm. Then say in the next sentence that a crash repeated on that same machine is a farm fault, after which such a finalize call runs on the hub's machine."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:1022
    summary: "\"Its rerun of a failed farm attempt goes to another peer\" has lost its subject, since the diff removed the sentence that named the call."
    fix: "Name the calls in the sentence, such as \"The rerun of a failed farm attempt of a call placed by `--host farm` or `beam.gate_host: farm`, or of a finalize call that prefers the farm, goes to another peer than the one that failed it while one is up.\""
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/farmchoice.go:125
    summary: "Doc comments still call the wait for peers the run's own, farm-first the call's host, and a peer rerun the one rerun, none of which holds for a finalize call that prefers the farm."
    fix: "In internal/gatecli/farmchoice.go, reword placeTier's and awaitPeers's `spent`, and placed's `waited`, to the wait that counts against the run's bound, and weighMachines's \"under a call whose host is farm-first\" to a call that places farm-first. In internal/gatecli/farmroute.go, do the same for placeRun's comment above `spent`, and drop \"the one\" from rerunOnPeer's opening sentence. In lymnet/farmcore/route.go, reword the FarmFirst and Waited fields and FarmFirstWait's doc the same way, naming no lym gate key there. In internal/gateslot/chooser.go, change ChoiceRecord.FarmFirst's \"the run's host is farm-first\" to the run being placed farm-first."
---

The change does what the board entry asks.
Under `auto` and `farm-first`, a finalize call with no `--host` prefers the farm, shares one two-minute bound over its runs, and then runs here.
Under a `farm` host and for a kept-off language row, it still never does.
The landing code needs no edit, since its retry acts only on calls that still end with no failed run.

`lym gate test ./internal/gatecli --tier 0 --tier 1` passed with the filter `TestPlacement|TestAwaitPeers|TestFallbacksOverAScriptedFarm`: 64 passed, none failed or skipped.
No real farm was turned off for this review.

### [MEDIUM] A peer rerun that passes with unmovable skips is failed as the code's fault

**Location:** `internal/gatecli/farmroute.go:403`

**Issue:** The first farm attempt gets no verdict, and the rerun on a peer passes with a test skipped for something the farm lacks.
When the tier's command has no `{args}`, or its counter kind selects no tests, `movable` is false.
The `default` branch then clears `cause`, and `failOnSkips` fails the run because "those tests did not run".
That end is no farm fault, so it counts as a judgement of the code and can start a fixer or blame a run of a landing batch.
A first attempt with the same skips is rerun whole on this machine, and a finalize call may now run here too.

### [MEDIUM] The mid-run loss with no peer left is untested

**Location:** `internal/gatecli/farmroute_integration_linux_test.go:426`

**Issue:** The new integration row keeps the farm up and has it give no verdict twice, so the run comes here through the end of `runFarm`.
The new `TestPlacement` rows cover a lease that ran nothing and a wait already spent, both before any farm attempt has run.
None reaches `rerunOnPeer`'s branch for a run no peer takes, which is what happens when the farm goes away during a run.
That case held the lock on `main` in the incident the entry describes, and a break there would stop landings again.

### [LOW] Farm skips of the first attempt are lost before the run here

**Location:** `internal/gatecli/farmroute.go:437`

**Issue:** The third run carries only the second attempt's skips.
If the first attempt crashed its runner after a skip and the second got no verdict, the list is empty.
The closing line then counts nothing, even when the local slots or build are refused and the test ran on no machine.

### [LOW] The move line names a host the call does not have

**Location:** `internal/gatecli/farmchoice.go:924`

**Issue:** `farmFirst()` is now true for a finalize call under `auto`, and `weighMachines` passes that on as `FarmFirst`.
When such a run moves from this machine to a farm's free slots, `moveLine` says the call's host is `farm-first`.

### [LOW] The release-wait passage no longer holds for the finalize call

**Location:** `docs/gate-farm.md:668`

**Issue:** The passage says every call but the release gate waits up to `farmcore.ReleaseWait` for a release and then fails.
A finalize call under `auto` or `farm-first` now stops waiting at `farmcore.FarmFirstWait` and runs on the sender's machine.
The sentence was already loose for other calls that may run there, and the diff adds the landing gate to them.

### [LOW] The crash-repeat sentence leaves out the finalize call

**Location:** `docs/gate-farm.md:1029`

**Issue:** A finalize call no longer keeps off the hub's machine, yet with one peer up its repeat goes to the machine that crashed.
The sentence limits that case to calls that keep off the hub's machine.

### [LOW] A sentence about reruns has lost its subject

**Location:** `docs/gate-farm.md:1022`

**Issue:** "Its" referred to the call placed by a `farm` host, in a sentence the diff removed.
It now follows a sentence about skipped tests.

### [NIT] Doc comments still describe one wait per run and farm-first as a host

**Location:** `internal/gatecli/farmchoice.go:125`

**Issue:** The wait is now shared over a finalize call's runs, a call under `auto` can be placed farm-first, and a run here can follow the rerun on a peer.
Comments in `farmchoice.go`, `farmroute.go`, `lymnet/farmcore/route.go` and `internal/gateslot/chooser.go` say otherwise.

## Rejected

- Handler: a rerun with a second peer up queues for that peer's slots with no bound, since this machine is no candidate while another peer is left to try.
  Every call's failed lease request already behaves so, and the bound covers waits for a peer to come back, not time queued for slots.
- Handler: the commit carries no `Root-Cause:` trailer.
  The entry is labelled an enhancement and changes a rule that worked as designed, so it asks for no bug fix.
- Handler: the shared wait could be raced by a run beside the farm attempt.
  `besideFarm` builds its own `execution`, and the runs of a call go one after another.
- Handler: the renamed finalize row in `TestPlacement` loosens a check, since it no longer wants a halt.
  The entry asks for that change, and a new row holds the halt under a `farm` host.
