---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/creelcli/smoke_broker_hostruns_test.go:264
    summary: "The two dropped tented calls held the only assertions that a merge step's `unresolved` paths and its `committed` field cross the broker, and no other test holds either."
    fix: "In internal/creelcli/smoke_broker_hostruns_test.go make three edits. (1) In the subtest AConflictIsStagedAndContinued, directly after requireConflict(t), put back the refused continue: `if status, out := step(t, continueMerge); status != 1 || !strings.Contains(out, `\"unresolved\":[\"`+conflicted+`\"]`) { t.Errorf(\"tented continue over a conflict = %d, %s; want a refusal listing %s as unresolved\", status, out, conflicted) }`. (2) In the closure resolveAndContinue, replace the bare `requireStep(t, continueMerge)` with `if out := requireStep(t, continueMerge); !strings.Contains(out, `\"committed\":true`) { t.Errorf(\"tented continue = %s; want it committed\", out) }`, which costs no extra run. (3) In the doc comment of checkGatedKindsRunOnTheHost, where it says the flow holds one call per step, add that a continue refused over a conflict is held too, since its unresolved paths cross the broker in an answer of their own. Leave the clean merge-in dropped. To prove the change, run internal/creelcli alone in the tier that holds its tmux tests. Unverified: that each assertion fails once the relay in internal/loomcli/brokerrun.go or internal/fabriccli/tented.go is broken."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md#Design decisions
    summary: "The goal asks for the next two heaviest packages within 60 s, but `internal/gatecli` is unpruned and measured at 70.6 s, for a reason the decision record does not hold."
    fix: "Leave the code in place and defer this finding to the run's parent. The added entry of 2026-12-17 retires the 30 s bar of internal/fabricengine alone and is silent on the 60 s bar of the next two packages. The parent either accepts internal/gatecli over that bar for this run, or files its pruning as a board note for a new task."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:6
    summary: "The change description says the change keeps every assertion, but the diff removes assertions on the tented merge calls."
    fix: "In _lym/landing/summary.md make two edits. (1) In the opening paragraph, replace `This change cuts the confined runs that repeat what another subtest already runs, and keeps every assertion.` with `This change cuts the confined runs that repeat what another subtest already runs.` (2) Rewrite the internal/creelcli bullet to match the test once F1 is applied: the tented broker smoke drops its clean-merge call, whose in-run conclusion the host merge test pins; it keeps the continue refused over an unresolved conflict, and it checks on its remaining continue that the committed result crosses the broker. Remove the sentence that the merge core's tests pin the unresolved refusal. If F1 is not applied, name both dropped assertions there instead and say that no other test checks them across the broker."
---

# Code review, round 1

The folds in `internal/fabricengine` are sound: each folded subtest still reaches the path its name states.
The drop in `internal/creelcli` goes one assertion too far, and one goal of the task is left for the parent to rule on.

I ran no test for this review.
The verify records hold green runs of this tree, and the run records bear out the package and test times the change description gives.

### [MEDIUM] The tented smoke no longer checks what a merge step answers across the broker

**Location:** `internal/creelcli/smoke_broker_hostruns_test.go:264`

**Issue:** The commit message says the in-run conclusion and the unresolved refusal "are pinned by the host merge test and the merge core's tests".
Those tests stop below the broker, and the host merge test has no continue over an unresolved conflict.

- On the host, `runBrokeredFabricMerge` in `internal/loomcli/brokerrun.go` has a branch that attaches `unresolved` to a failed run's answer.
- In the tent, `runMergeStepTented` in `internal/fabriccli/tented.go` decodes that answer and prints the paths.
- No test names `runMergeStepTented`, `hostMergeAnswer` or `InstallHostMergeRunner`.
  The one merge row of `internal/loomcli/brokerrun_integration_test.go` is a merge-in refused for a missing policy.
- `TestCommand_MergeScenario` and `TestWriteMergeEnvelope` in `internal/fabriccli` check the envelope in process only.

If either side of that relay broke, a tented writer would get a refusal that does not name the paths to resolve, and no test would fail.
The `committed` field is in the same position, though the remaining tented continue can check it at no cost.
The goal licenses dropping only tests "whose coverage another test already holds", and no commit carries a `Loosened-Check:` trailer.

Two lenses raised this, `code-affected-set` and `code-scope`.

### [MEDIUM] `internal/gatecli` is over the 60 s bar, and the record does not exempt it

**Location:** `_lym/landing/summary.md`, section "Design decisions"

**Issue:** The change description names `internal/gatecli` among the three heaviest packages, leaves it unchanged and reports 70.6 s for it.
Its reason is that the package's farm tests "are being moved in a concurrent change".
The goal asks for "the next two heaviest packages within the 60 s budget".
The parent's added entry tells the run to finish the pruning in hand, measure and land, and it retires the bar of `internal/fabricengine` only.
Whether that covers `internal/gatecli` is the parent's call.

### [LOW] The change description claims that every assertion is kept

**Location:** `_lym/landing/summary.md:6`

**Issue:** The opening paragraph says the change "keeps every assertion".
The diff removes the `"committed":true` and `"unresolved"` assertions on the tented calls, and the description's own `internal/creelcli` bullet says both calls are dropped.

## Focus questions settled

- **Dropped tented calls:** the crossing to the host is not held elsewhere for either answer; see the first finding.
  The comments and the remaining subtests agree with what is called, and nothing used the dropped files.
- **Fast-forward fold:** no defect.
  The test pushes the local parent and then adds a commit at origin alone, so only the step's own fetch can supply the expected tip.
- **`FETCH_HEAD` fold:** no defect.
  The link is in place for the whole merge and lifted after it.
- **Source-off-parent fold:** no defect.
  The recorded source is the own tip, which is on neither parent tip, and the same continue passes once the record is restored.
- **HEAD on another pair's branch:** no defect.
  HEAD names that branch from before the merge until after the continue.
  The ordinary case, a continue with HEAD on the own branch, is still held by the tented smoke.
- **Merge-gone refusal:** no defect.
  The record written back has a conflicted outcome and the checkout has no merge, which is the state the reset left.
  The first continue reaches the conclude refusal and the second the recorded-merge-gone reason, as before.
- **Dependency between subtests:** no defect.
  With an empty `abortedRecord` the last subtest fails on its reason assertion, the test's comment states the order, and no subtest follows.
- **Both nested repositories in one stage:** no defect.
  Each is checked by its own name, and each pathspec is walked on its own.
- **Commit message counts:** ten merges, four repeating and two forms without a pathspec all match the base version.
  The claim of coverage in `2a09544f1` does not hold; see the first finding.

## Rejected

- The first merge-gone check accepts any error, so a decode error from an empty `abortedRecord` would pass it: the next assertion in the same subtest then fails, so the break still shows.
- `docs/research/finalize-webster-gate-time.md` quotes older times for the changed tests: it is a dated measurement report that says it is not kept current.
- No test moves to a later tier: the goal names that as one of three means, and the parent's entry does not require it.
