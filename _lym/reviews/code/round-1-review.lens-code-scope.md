```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing the diff's changes to the board entry's goal points and the `Added after Discussion` entry.

**Decisions**
- G1: find what signals step loops across worktrees at once.
- G2: record the cause where lym itself stops a loop, so the halt names it and a deliberate stop is not reported as a failure.
- A1 (parent, 2026-12-17):
  - the run state stays `failed`, so no driver restarts the loop;
  - a new `deliberate-stop` kind, through an envelope flag and a `ClassifyHalt` case;
  - an outside signal stays `interrupted-stop`, and its halt says the sender was outside lym.

**Changes and what each traces to**

| Change | Traces to |
|---|---|
| `runproc` end notice: `notice.go`, `end.go`, `record.go` pruning and removal, `doc.go` | G2 |
| `LoopSpec.EndedBy`, the sender clause in the signal mark, the `sender` log attribute | G2, A1 |
| `EndedBy` armed in loom and batten | G2 |
| `DeliberateStopCause`, `loopEndedByLym`, the `cause` parameter, `deliberate_stop` | G2, A1 |
| `AnomalyDeliberateStop`, `ClassifyHalt`, `haltNote.Deliberate`, `loomAfterInterrupt` | A1 |
| `battenLoopSpec` moved to `battencli/looparm.go`, ratchet entry 1157 to 1122 | Forced: `arm.go` sat at its ratchet, so the `EndedBy` lines could not go in. The other moved lines are unchanged, and the ratchet is tightened. |
| Tests and package docs | Forced by the above |

No change is unrequested scope.

**Decisions and what builds them**
- G1: no code. Only the change description answers it, and it says the sender cannot be proven. Finding 1 names a lym path of this shape that the description does not mention.
- G2: built for a loop whose own record the end selects. Findings 1, 3 and 4 are the gaps.
- A1, outside sender: built. The clause reaches `loop.detail` and loom's halt note. It is false for the loops in finding 1.
- A1, `deliberate-stop` kind, flag and case: built, except on the teardown stop (finding 3).
- A1, no driver restarts the loop: the state is kept `failed`, but that does not give the effect (finding 2).

**Findings**

1. **BLOCKING, scope, `internal/runproc/end.go:269`.** A loop that lym ends as a descendant of another record gets no notice, so its halt says the sender was outside lym.
   - Notices are written only for `todo`, the selected records of the one owner being ended. `planRecords` also sends SIGTERM to every process below those records, whatever owner they registered under.
   - Concrete path: `EndRole(..., RoleDobby, ...)` at `internal/orchcli/cli.go:394` and `internal/loomcli/pawlwiring.go:520`. The dobby starts each `lym batten run <slug>` pass as its own child (`internal/beamcli/dobbydeps.go:1214`, `Detach` is only `Setsid`). That pass starts the keeper, and the keeper starts the loop.
   - Those loops are registered under the run's slug, so `ReadOwnEndNotice` finds nothing there. They are marked `from a sender outside lym's ends` and halt as `loop-exited`.
   - One such end signals the loops of several runs at once, which is the shape of event G1 asks about. I read this from the code and did not run it, and I do not claim it caused the incident.
   - Fix: also write a notice for each signalled descendant that has a record under any owner in `dir`.

2. **MEDIUM, scope, `internal/shedverbs/loopwait.go:720`.** A live Go driver still re-steps a deliberate stop, against A1's "so no driver restarts a loop lym meant to end".
   - The stop keeps kind `interrupted` and the row's interrupt policy. `decideDrive` re-steps `interrupted` under `reinvoke` while the repair cap allows, and never checks for `failed` (`internal/sheddriver/driverules.go:337`).
   - Every loom row but `Weave` is `reinvoke` (`internal/loomshed/interruptpolicy.go:17`), and so is batten's Run-Shed (`internal/battencli/arm.go:475`).
   - `sheddriver` does not decode `deliberate_stop` (`driverules.go:101-115`). The stop's own way forward also says to re-run the step.
   - This needs a driver that outlives the end. An end of the whole owner normally ends a registered driver too.
   - The claims in `internal/shedverbs/doc.go:118`, `internal/loomcli/doc.go:14` and the change description are therefore not borne out.
   - Fix: hand a deliberate stop back in `decideDrive`, or give it the `handback` policy.

3. **MEDIUM, scope, `internal/shedverbs/loopwait.go:615`.** The teardown's own stop is still reported as `loop-exited`, with no `deliberate_stop`.
   - The teardown kills the loop with SIGKILL and leaves its mark (`internal/pairteardown/loop.go:33`, `:82`). `deadLoopStop` knows this case and words it "the pair's session end stopped the loop", but keeps `cause := loopExitedCause`.
   - A1 asks for the flag on the dead-loop envelope of a loop lym meant to end, and the new constant's comment names a teardown as such an end (`internal/shedverbs/loop.go:187`).
   - This path runs no interrupt hook, so only the envelope and the status error are wrong.
   - Fix: set `cause = DeliberateStopCause` in the teardown branch.

4. **LOW, scope, `internal/shedverbs/loopwait.go:678`.** `loopExitedEarlyStop` hard-codes `loopExitedCause` and never asks `loopEndedByLym`.
   - The loop records signals from the start of `runLoop` but registers only at `OnStart`, after its pid file is written. A lym end in that window reaches it through the keeper's record and leaves no notice for it.
   - The window is short, and the fix for finding 1 does not cover a loop that has no record yet.

**Tool calls (3)**
- Interrupt policy tables and hooks in `loomshed`, `battencli` and `loomcli`: my context had the driver rule but not which rows are `reinvoke`.
- `internal/battencli/arm.go:400-465` and the `Detach` and `RoleDriver` call sites: needed to confirm batten's loop arming and the parent chain from dobby to loop.
- `killLoopProcessPlatform` and the teardown order in `internal/pairteardown`: my context had the caller, not the signal it sends.

I created no throwaway repository.
