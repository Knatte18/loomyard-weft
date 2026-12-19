---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `farm-keep-runs-on-septim` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F6` (MEDIUM): Setting the leaser's asksForFarm for farm-first makes a recent SSH start of the chosen peer's server an expected dial. On a hub whose peer machine is simply down, each farm-first run waits up to farmcore.StartRetry for a start the call itself stamped before running locally. Before, such a run paid no wait. Fix: Two choices for the author. (a) Accept the wait for a started server, and say in the GateHostFarmFirst comment and in farmdoc.go that a farm-first run also waits for a start of the farm's server over SSH. (b) Narrow it: add to listenerLeaser a field `awaitsStart bool`, set it in peerFarms to `e.asksForFarm() || len(e.keptOff) > 0` without farm-first, and have awaitedDial's SSH-start branch (farmroute.go:146) require it. A farm-first call then awaits only a fresh listener's first dial. Add a row to the asksForFarm table test in internal/gatecli/farm_test.go (the one around line 238) for the narrowed case.
- `F7` (MEDIUM): A farm-first run on the farm when a redeploy restarts the farm's server ends with no verdict and still reruns on this machine, which the description keeps as unchanged. The goal's Why counts these local reruns, and its Change asks a farm redeploy to hand a run over or wait rather than run it locally. Fix: Two choices for the author. (a) Build it: in runFarm's no-verdict rerun, for a farm-first run whose peer reads as pendingFarm (farmNamed(e.peerFarms(), peer)), place the rerun as placeRun places the first attempt, so it waits for that peer through awaitPeers, as the kept-off branch already sends its rerun to a peer. (b) Accept the gap, which needs the parent's ruling, and keep the description's statement. Unverified: whether a deploy restarts the server under an active run or waits for active runs to end. update.go:200 names a release taken once active runs end, and deploy.go:459 names a deploy that restarts the server.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): A connected farm's Down or BuildDown refusal is dated from the connection's Since, so a deploy or update marked on a connection older than farmlisten.RedialGrace reads as refused past grace at once, and a farm-first run goes local instead of waiting for the new build. Fix: Date the refusal from when the cause was set, not from the connection. In lymnet/farmlisten/state.go add to Farm a field `DownSince time.Time` with tag `json:"down_since,omitzero"`, documented as when Down or BuildDown last went from empty to set. Set it under h.mu in every writer that sets either cause on a held farm: markDown (update.go), markBuildDown (update.go), markPeerDown (deploy.go) and recordProvision (accept.go). Set it to time.Now().UTC() when the farm had neither cause before and one is now set, and clear it when both are empty. In listenerLeaser.Farm (internal/gatecli/farmroute.go:121-122) use `cmp.Or(record.Farms[0].DownSince, record.Farms[0].Since)` as the farmRefusal's since. A record from an older listener has no down_since, and the cmp.Or falls back to the connection's time for it. Add a row to an existing table test that writes a listener state with a connected farm. The row holds a Down set later than RedialGrace after Since, and asserts that a farm-first decideRoute still waits. No test of listenerLeaser.Farm with a connected farm was found in internal/gatecli/farm_test.go, so which table takes the row is unverified. In _lym/landing/summary.md, under Build mismatch and deploy, replace the claim that the refusal is brief with what the code then does. Unverified: whether a deploy over SSH (deploy.go:557) clears Down before the farm redials. I did not read that redial path.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add farm-keep-runs-on-septim --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule farm-keep-runs-on-septim --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue farm-keep-runs-on-septim --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept farm-keep-runs-on-septim` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/farm-keep-runs-on-septim/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/farm-keep-runs-on-septim/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/farm-keep-runs-on-septim/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/farm-keep-runs-on-septim/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/farm-keep-runs-on-septim`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/farm-keep-runs-on-septim`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept farm-keep-runs-on-septim` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue farm-keep-runs-on-septim` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/farm-keep-runs-on-septim`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
