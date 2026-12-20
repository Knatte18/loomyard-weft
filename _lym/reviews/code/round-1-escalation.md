---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `farm-ram-root-from-memory` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F10` (LOW): The set form of ram-root changes how much of the machine's memory the farm takes, yet it refuses neither in a tent nor under a strand, unlike slots, which also changes the farm's capacity. Fix: Choose one. (a) Have the set form, when size != "", call refuseGrant(d) first and return its refusal through outputErr. Then move ram-root in internal/peercli/doc.go from the list of verbs that refuse neither to the paragraph of the verbs that refuse. (b) Keep it as it is, and add a sentence to internal/peercli/doc.go saying why a size change is not the operator's alone to decide.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): On a WSL farm the RAM root never grows past 16 GB, since step 1 sizes WSL's memory for the least root only, and an own-user WSL machine keeps WSL's default memory, which the slots' share already eats. Fix: In renderWindowsSetupScript and step 1's PowerShell, size WSL's memory from the host instead of from the least root. Step 1 reads the host's memory as $hostmb=[int64]((Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory/1MB). Do not name it $host, which is a PowerShell automatic variable. It takes $want = the larger of {wslmb} and $hostmb less a Windows reserve. That reserve is a new named constant in lymnet/peerengine/ramroot.go beside machineReserveMB, rendered through a new {windowsreservemb} placeholder. Step 1 raises memory to $want where the setting is lower, and writes memory=<$want in GB, rounded down>. Keep {wslmb} as the floor, so a set size still gets the memory it needs. Update the step 1 rem lines to name the host-based target. Update docs/gate-farm.md (the Windows script list, Settings the Windows script leaves alone, RAM root size) to say that WSL's memory follows the host's memory less that reserve. For an own-user machine in WSL, which gets no Windows script, add one sentence to docs/gate-farm.md RAM root size and to the ram-root Long text in internal/peercli/cli.go. It says that WSL's memory, which .wslconfig memory sets and which defaults to half the host's, bounds the root, and that a larger memory there grows it. Extend the Windows-script assertions in lymnet/peerengine/peerengine_test.go TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot with the rendered reserve. Unverified: the exact Windows reserve to choose, which is the fixer's call within the repository's sizing rules.
- `F2` (BLOCKING): Step 3's shell line hard-codes /proc/meminfo, although the same diff declares that path once as netdirs.MemInfoFile, which PATTERN-code-conventions' named-constant rule forbids. Fix: In the step 3 line of the Windows script template in lymnet/peerengine/windowssetup.go, replace the literal /proc/meminfo with a {meminfo} placeholder. Add "{meminfo}", netdirs.MemInfoFile to the strings.NewReplacer in renderWindowsSetupScript. Add "meminfo" to the placeholder list in lymnet/peerengine/peerengine_test.go TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot. The asserted step 3 substring there keeps the rendered /proc/meminfo.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add farm-ram-root-from-memory --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule farm-ram-root-from-memory --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue farm-ram-root-from-memory --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept farm-ram-root-from-memory` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/farm-ram-root-from-memory/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/farm-ram-root-from-memory/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/farm-ram-root-from-memory/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/farm-ram-root-from-memory/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/farm-ram-root-from-memory`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/farm-ram-root-from-memory`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept farm-ram-root-from-memory` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue farm-ram-root-from-memory` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/farm-ram-root-from-memory`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
