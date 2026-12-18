---
round: 2
cause: decision
unreadable: false
live_red: false
at_hard_cap: true
---
# Escalation — review segment `Code-Bouncer`, round 2

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `dobby-runs-in-process` has stopped at round 2 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F1` (BLOCKING): No pause holds an in-process pass's network git and GitHub calls, and none of them is marked in flight. The dobby process has no pause gate: it runs in the hub root, so InstallNetworkGate returns before installing one. A hub-wide pause, a run's pause and an adopt's Bolt hold therefore no longer hold a running pass. A pass in its own process was held. The setGateSlug comment (inprocess.go:73) and the change description's Open risks say the passes share the dobby's gate, and that gate does not exist. Fix: Install a pause gate that the network calls of a dobby's in-process passes go through. (a) Preferred, as round 1 asked: carry the pass's slug on its context and have pauserecord.Network and Admit read it before the installed gate's Geometry.Slug, through the gitexec, githubclient, gitrepo and fabricengine callers. (b) Minimum: in internal/beamcli/cli.go runDobbyWith, once placeDobby has resolved prime, call tendercli.InstallNetworkGate(lymcwd.WithCwd(ctx, prime.WorktreePath()), &hubSlug, tendercli.DetachedChild{}, true) with hubSlug set to "". beamcli already imports tendercli. That makes a hub-wide pause and the prime's pause hold the passes and mark their calls, though a run's own slug pause still does not. With either option, rewrite the setGateSlug doc comment in internal/battencli/inprocess.go and the Open risks bullet of _lym/landing/summary.md to state what holds a pass. Under (b), name the gap that a slug pause leaves. Unverified: that lymcwd.ResolveWorktree accepts prime.WorktreePath() on a subpath-anchored hub. Also unverified: whether a gate on the dobby's own loop holds a dobby step that must run during a pause, such as the catch-up or the hibernate request. The dobby carries clihelp.RunProcessAnnotation, so it was meant to be held, but no gate was ever installed for it. Handed to you by the round's fixer, which found that no fix round can build it: The finding holds: no pause gate holds or marks the network git and GitHub calls of a pass the dobby runs in its own process, an adopt's hold included, although a pass in a process of its own was held. No fix at the finding's site is sound. Option (b), a hub-scope gate on the whole dobby process, was built and backed out: a fresh dobby owes a catch-up (dobbyengine recordStart), runs it synchronously before the tick hook that runs the hibernate carrier, and the catch-up's calls would wait at the gate under a hibernate's own hub pause, which only that carrier lifts. The gate wait also ignores the pass's context, so a cancel could not free a held pass, and (b) never holds a run's slug pause or an adopt's hold. Option (a) threads each call's slug and context through gitexec, githubclient, gitrepo and fabricengine, well beyond the finding's site. Parent's call: accept that a running pass is not held by any pause (the change description now says so), or send the run back to design option (a), with a gate wait that ends with the pass's context and leaves the dobby loop ungated.
- `F4` (MEDIUM): RunPassInProcess recovers a panic only on the pass's own goroutine, so a panic in a goroutine the pass starts still ends the dobby and every other run. Two more facts bear on the parent's ruling. A recovered panic leaves every file lock the pass held without a defer held by the long-lived dobby. One example is the board write lock fabricengine.Bolt.runPull takes inside runRule (bolt.go:411-426), which it releases only on the paths that return. A process exit used to free such a lock, so a panic now blocks every run. Also, the dobby gives a panicking run another pass on the next probe tick, so a run that panics every time is retried and not halted. Fix: Parent's choice. (a) Build the containment: add a deferred recover to every goroutine the batten and shed pass path starts, starting with stopOnCancel's watcher in internal/battencli/inprocess.go. After a recovered pass panic, have the dobby halt that run, for example with a park the probe tick does not re-pass, and re-exec once no other pass is in flight, so the locks the panicked pass held are freed. (b) Rule that the goal's containment covers the pass's own goroutine only, and record in the change description's Open risks that a recovered panic can leave hub locks held until the dobby restarts, and that a panicking run is retried on each probe tick.
- `F6` (MEDIUM): Once a replaced binary is seen, no pass of any run starts until every pass in flight has ended, and a pass can run for hours. One lym install therefore stalls every other run's passes for that long. Fix: Parent's choice. (a) Accept the stall as the price of an in-process re-exec, and state it in the change description's Open risks and in the dobbyengine doc. (b) Bound the hold, for example by letting passes start again once the hold has stood past a set time, and re-exec only at a moment with no flight.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): No pause holds an in-process pass's network git and GitHub calls, and none of them is marked in flight. The dobby process has no pause gate: it runs in the hub root, so InstallNetworkGate returns before installing one. A hub-wide pause, a run's pause and an adopt's Bolt hold therefore no longer hold a running pass. A pass in its own process was held. The setGateSlug comment (inprocess.go:73) and the change description's Open risks say the passes share the dobby's gate, and that gate does not exist. Fix: Install a pause gate that the network calls of a dobby's in-process passes go through. (a) Preferred, as round 1 asked: carry the pass's slug on its context and have pauserecord.Network and Admit read it before the installed gate's Geometry.Slug, through the gitexec, githubclient, gitrepo and fabricengine callers. (b) Minimum: in internal/beamcli/cli.go runDobbyWith, once placeDobby has resolved prime, call tendercli.InstallNetworkGate(lymcwd.WithCwd(ctx, prime.WorktreePath()), &hubSlug, tendercli.DetachedChild{}, true) with hubSlug set to "". beamcli already imports tendercli. That makes a hub-wide pause and the prime's pause hold the passes and mark their calls, though a run's own slug pause still does not. With either option, rewrite the setGateSlug doc comment in internal/battencli/inprocess.go and the Open risks bullet of _lym/landing/summary.md to state what holds a pass. Under (b), name the gap that a slug pause leaves. Unverified: that lymcwd.ResolveWorktree accepts prime.WorktreePath() on a subpath-anchored hub. Also unverified: whether a gate on the dobby's own loop holds a dobby step that must run during a pause, such as the catch-up or the hibernate request. The dobby carries clihelp.RunProcessAnnotation, so it was meant to be held, but no gate was ever installed for it.
- `F14` (BLOCKING): The bootstrap child now starts with exec.CommandContext on the pass's context, so a cancel ends that run's process with os.Process.Kill, outside runproc. PATTERN-child-processes says a run's processes are ended or signalled only through runproc, and a site that signals one by any other route is a review finding. Fix: In the Spawn seam in internal/battencli/wire.go, go back to exec.Command and remove cmd.WaitDelay. Call proc.Detach(cmd), then cmd.Start(). Register the child with runproc.Register(fabriclayout.RunProcDir(location.HubPath), slug, record), where record is runproc.ChildRecord(cmd.Process.Pid, role, cmd.Args). Then cmd.Wait() and runproc.Remove the same record. The cancel's End then ends the child through its own record, as the end_test.go row for an in-process host shows with pid 78. Add the internal/proc import to wire.go. Keep childSpawnError on the wait error and the captured output. Unverified: which runproc role fits a loom bootstrap child. When none does, add a role constant with its doc comment beside RoleCapture in internal/runproc/record.go. Also unverified: whether this seam runs in the in-process pass or in the step loop process. In the step loop process, the loop's group end reaches the child already, and the registration is still what the rule asks for.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add dobby-runs-in-process --by parent`.
Record every other call on the run with `lym loom decision rule dobby-runs-in-process --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling accept dobby-runs-in-process` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/dobby-runs-in-process/_lym/reviews/code/round-2-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/dobby-runs-in-process/_lym/reviews/code/round-2-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/dobby-runs-in-process/_lym/reviews/code/round-2-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/dobby-runs-in-process/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/dobby-runs-in-process`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/dobby-runs-in-process`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with the one option this round has.
This round is at or past the perch's hard cap, so the segment can only be accepted:
   - `lym loom circling accept dobby-runs-in-process` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/dobby-runs-in-process`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
