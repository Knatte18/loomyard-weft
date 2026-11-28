---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    location: internal/landingshed/fixerrun.go:113
    summary: The run doc comment says a commit the task head holds after the session was judged by the landing gate, which is false on the escalate, dirty, timeout and no-report ends, where no gate ran over the last head.
    fix: "In the doc comment of `fixerRun.run`, replace the two lines `// Such a commit is in the task worktree, so the landing gate judged it.` and `// That holds for a commit older than the session and for one the session made and the branch's pusher sent.` with `// Such a commit is in the task worktree: on a fixed end the landing gate passed over it, and any other end halts the row on its own reason.` followed by `// That holds for a commit older than the session and for one the session made and the branch's pusher sent.` Change no code."
    origin: handler
  - id: F2
    severity: LOW
    class: design
    location: internal/landingshed/fixerrun_test.go:537
    summary: The task head read that moved after the session has no test of its failure path, which now returns the error together with the attempt record holding the charged turn.
    fix: "In `fixerrun_test.go`, add a `headErr error` field to `fixerRunFixture` beside `ancestorErr`, and make the fixture's `TaskHead` seam return `fx.head, fx.headErr`. Beside the subtest `a failing ancestry query over a moved remote tip is returned as an error`, add a subtest `a failing task head read over a moved remote tip is returned as an error`: set `fx.headErr = errors.New(\"head read broke\")`, give one turn that writes `fixedReport` and sets `fx.remoteTip = \"remote-2\"`, run `fx.execute(t, FixerAttempts{Entry: 1})`, and assert that the error wraps `fx.headErr` and contains `read the task head`, that the returned record has `Spent: 1`, and that `ReadFixerAttempts(FixerAttemptsPath(fx.deps.RecordsDir, fixerTestRow), 1)` returns that same record."
    origin: lens:code-tests
  - id: F3
    severity: NIT
    class: design
    location: internal/landingshed/fixerrun.go:189
    summary: The task head is read before the deleted-ref check, so a failed head read turns a deleted ref's pushed halt, with its way forward, into a row error, though that halt never uses the head.
    fix: "In `fixerRun.run`, move the `taskHead, err := f.deps.TaskHead()` read and its error return inside the `if remoteAfter != \"\"` block, ahead of the `IsAncestor` call, declaring `var taskHead string` before that block so the else branch still assigns `outcome.taskHead`. Then change the `taskHead` field comment of `fixerOutcome` to `// taskHead is the task head after the session; set for a pushed end whose ref still has a tip.`"
    origin: lens:code-correctness
---

### [LOW] The run doc comment claims the landing gate judged every held commit

**Location:** `internal/landingshed/fixerrun.go:113`

**Issue:** The doc comment of `fixerRun.run` says a remote tip the task head holds after the session is excused because "Such a commit is in the task worktree, so the landing gate judged it."
That holds on a fixed end, where `judge` passed the landing gate over the head the session ended on.
It does not hold on the other ends the excuse also reaches:
an escalate report halts before `gate.check` runs (`fixerrun.go:340-347`),
a dirty last turn halts before the report and the gate (`fixerrun.go:326-330`),
and a timeout or no-report end never reaches the gate either.
The code is right, since each of those ends halts the row on its own reason, but the comment gives a reason that is false on those paths.

### [LOW] No test drives a failed task head read after the session

**Location:** `internal/landingshed/fixerrun_test.go:537`

**Issue:** The diff moves the `TaskHead` read from before the session to after it (`fixerrun.go:189-192`).
A failure there now returns with `session.rec`, whose turn is already charged on disk, where before it returned `rec` before any charge.
The fixture's `TaskHead` seam (`fixerrun_test.go:181`) cannot fail, and no test in the package exercises the `read the task head` error, so a wrong record or a swallowed error on this path would pass the suite.

### [NIT] The task head is read for a deleted remote ref

**Location:** `internal/landingshed/fixerrun.go:189`

**Issue:** When the remote ref is deleted (`remoteAfter == ""`), the run still reads the task head before the ancestry guard and stores it in `outcome.taskHead`, which the deleted-ref branch of `haltReason` (`fixerrun.go:418-421`) never reads.
A failure of that read replaces the deleted-ref halt, whose way forward tells the operator to check why the branch is gone, with a row error.

## Rejected

- The fixer could merge a foreign push into the task branch during the session, and the head after the session would then hold it, so it passes. The board entry's `## What to do` asks for this very rule, reading the tip against the task head after the session, and keeps the stop only for a tip holding commits the worktree lacks. On a fixed end the landing gate judged those commits too, so this is the asked-for behaviour, not a defect.

## Focus coverage

Every focus entry was driven:

- The order of the session end, the remote-tip read, the head read and the ancestry test was traced on every end. On a held move each end keeps its own halting reason. A deleted ref or a tip the head lacks still ends pushed.
- The comments were checked against every path; see F1.
- A head read failure leaves the record charged and consistent, and the caller stores it (`parentalign.go:394-397`). No other reader depended on the earlier read; see F2 and F3.
- Each changed and new test row fails under the old start-head check, and the start-head row fails under a head-equality-only check.
- The stencil's "editing passage above" points at `{{.edit_directive}}`, which renders at line 16, above the Rules section. Both engines' passages carry the permission the rule overrides. The other landing prompts already forbid pushing, committing or running git.
- No spec, doc, package comment or stencil outside the diff still states the old rule.
- Each claim in the change description holds against the diff. The `two-way` door holds: the diff changes no record or board format, no config meaning, deletes no data and pushes nothing outward, and the halt prefix the hand-back check reads is unchanged.
