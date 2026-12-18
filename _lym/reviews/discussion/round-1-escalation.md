---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Discussion-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Discussion-Bouncer` for task `tent-grants-by-c0d30c-decisions` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F11` (MEDIUM): D1 and D11 make this task's landing wait on tenter-hub work no entry holds: fixture changes for D4 to D8 and D10, a `size` key in tenter's code, and a release after v0.13.0 whose version is unnamed. Whether this is one landing task or several (ledger Q13) is the parent's call, and only an orch or the operator can ask the tenter hub for the work. Fix: For the parent: decide whether this design lands as one task waiting on a tenter release, or is split (for example lym-side D3, D6 to D9, D12 and D13 apart from the fixture-bound parts). Arrange the tenter-side task for the fixture changes, the `size` key and the release. Record the call with `lym loom decision add`, naming the tenter release lym bumps to.
- `F12` (MEDIUM): D5 contradicts the Decided section of board note `trial-step3-rerun-cs-sbone`, which holds that NuGet's http-cache lands in the scratch home and that the host's `~/.nuget/packages` is the read-only package folder. No Added-after-Discussion entry or `Decision for` note answers which wins (ledger Q12). Fix: For the parent: rule whether this design replaces the NuGet decisions of note `trial-step3-rerun-cs-sbone` once it lands, and whether that note's trial reruns against this design's release instead of v0.13.0. Record the call with `lym loom decision add`.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): D4 asks Codex's `writable_roots` to name the per-hub agent cache, but that setting is a static shipped list that expands only a leading `~/`. A per-hub literal breaks the record's own PATTERN-lym-files constraint, and naming the parent `~/.cache/lym-agent/` breaks D4's bound that no hub reaches another hub's cache. Fix: In D4, replace the sentence "The Codex engine's `writable_roots` name the same per-hub directory in place of the two machine-wide ones" with a stated mechanism. Example: codexengine's Prepare adds the per-hub agent cache that `internal/lymdirs` builds to the writable roots it hands Codex, beside the records checkout and git dirs it already adds, and `internal/shuttleengine/codexengine/template.yaml` drops `~/.cache/lym-agent/go-build` and `~/.cache/lym-agent/go-mod` from `writable_roots`. Add the bound that goes with it: a Codex session writes only its own hub's cache. Keep the PATTERN-engine-parity constraint line pointing at D4. Unverified: the exact Prepare function that assembles the roots; `configuredWritableRoots` in `internal/shuttleengine/codexengine/config.go` and the comment at `codexengine.go:387` are where the plan writer starts.
- `F2` (BLOCKING): The acceptance criteria prescribe test tiers above the lowest that fits, against PATTERN-test-speed, and new tests where an existing table already covers the behaviour, against the test-economy rule. D2's nested `go test` asks for tier 2, which needs a tmux server it does not use. D4's placeholder fill and creation asks for a new tier-1 table test, though `TestForAgent` (tier 0) already holds the rows `CreatesTheGoCachesTheEnvNames` and `AnAccountDirWithoutTheLoginFileFailsAsAnOlderPolicy`. D5 and D6 name no existing test ("one test", "the start test"). Fix: Rewrite these Acceptance-criteria bullets in decision-record.md. D2: a tier-1 test in `internal/tenting`, beside the tier-1 tenter-start tests in `agentpolicy_hub_linux_test.go`; it is a new behaviour, so a new test is admitted. D4: rows of `TestForAgent` in `internal/tenting/tenting_test.go`, tier 0. One row replaces `CreatesTheGoCachesTheEnvNames` and pins the `${agent_cache}` value, its creation and that two hubs differ; one row pins the refusal of a link or outside value. D13: a row of `TestForAgent` beside `AnAccountDirWithoutTheLoginFileFailsAsAnOlderPolicy`, tier 0. D5: rows of `TestForAgent` (session start) and `TestCodeRunConfinement` in `internal/shuttleengine/tenter_test.go` (host-started code run), both tier 0; keep the tier-0 `env.keep` test. D6: the `PATH` rewrite rows at tier 0 in the test of the function that builds the start's `PATH` (see F3 for that site); the npmrc probe as a row of `TestConfinement_CheckProbesReads` in `internal/tenting/probe_test.go`, tier 1. Unverified: that the tent-block values land in `Confinement.Env` where `TestForAgent` can read them; the plan settles the field.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

Record the answer with `lym loom decision add tent-grants-by-c0d30c-decisions`.
The verbs that record the segment's outcome:

- `lym loom circling continue tent-grants-by-c0d30c-decisions` for a round over the amended record
- `lym loom circling accept tent-grants-by-c0d30c-decisions` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/tent-grants-by-c0d30c-decisions/_lym/reviews/discussion/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/tent-grants-by-c0d30c-decisions/_lym/reviews/discussion/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/tent-grants-by-c0d30c-decisions/_lym/reviews/discussion/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/tent-grants-by-c0d30c-decisions/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/tent-grants-by-c0d30c-decisions`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/tent-grants-by-c0d30c-decisions`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept tent-grants-by-c0d30c-decisions` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue tent-grants-by-c0d30c-decisions` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/tent-grants-by-c0d30c-decisions`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
