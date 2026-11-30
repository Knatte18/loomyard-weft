```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a goal point of the decision record's `## Goal`.

**Decisions.** The answer key is the decision record alone. Its `## Goal` has one Idea with two alternatives, and the record has no `Added after Discussion` entries.
- **G1:** find the sleeps and polling waits in `TestSmokeStatusStrandAcrossDriverSeeds` and `TestSmokeTeardown`, and replace them with waits on the event they stand for.
- **G2:** or split those two tests into parallel rows.

**Per change:**
- **C1: `reapTimeout` engine field** (`internal/reedengine/lock.go:56-58,132`, `lifecycle.go:1005,1111,1123,1215`, `hold.go:60`, `replace.go:104`, `strand.go:290,890`). Traces to G1.
  - The removed `DownForceKillsSighupImmunePaneChildren` step waited out the production 15 s reap window. Making the window injectable is what removes that wait.
  - The reads in `hold.go`, `replace.go` and `strand.go` and in the server-gone and socket-reap waits are forced by C1. Once the bound is one engine field, every teardown that read the constant reads the field, and no other behaviour changes. They are not unrequested scope.
- **C2: the force-kill check moves to `internal/reedengine/downforcekill_integration_test.go`**, and its removal from `internal/reedcli/smoke_teardown_test.go` (old lines 94-152). Traces to G1.
  - It replaces two waits: the 15 s production reap wait becomes a 3 s injected one, and the payload's fixed `sleep 5` becomes a late child forked in the SIGHUP handler, which is a wait on the event.
  - Moving the test out of `TestSmokeTeardown` is forced: the commit message and `summary.md` "Design decisions" say the field is reachable only from inside `reedengine`.
- **C3: `TestSmokeTeardown` steps each get their own hub and call `t.Parallel`** (`newHub` closure; the `if !t.Run(...) { return }` chaining dropped). Traces to G2.
- **C4: `TestSmokeStatusStrandAcrossDriverSeeds` and its four scenarios call `t.Parallel`**, with an updated doc comment (`internal/loomcli/smoke_drivingsurface_test.go:113-114,117,140,212,252,334`). Traces to G2.
- **C5: commit `1ba79256f`, a comment line-break fix.** Forced by C2's new comment, not unrequested scope.

**Per decision:**
- G1 is built by C1 and C2, for the waits that were production durations or fixed sleeps. The remaining polling waits in both tests are untouched, which the Goal's "or" allows, given G2.
- G2 is built by C3 for `TestSmokeTeardown` and C4 for `TestSmokeStatusStrandAcrossDriverSeeds`.

**Findings:** none. Every change traces to G1 or G2 or is forced by a traced change, and both goal points are built for both named tests. Evidence: `_lym/discussion/decision-record.md:3-13`; diff pieces 001, 002 and 003; the commit log of `4dc99a25d..HEAD`.

**Tool calls:** none. Everything needed was already in the inherited context.
