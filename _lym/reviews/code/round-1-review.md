---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/tenterreach.go#checkHostGit
    summary: The wrapper blames the host git policy for every CheckHostGit error, including a timed-out check start, a tenter that cannot start, a stage directory that cannot be made and a Close failure after a passing check
    fix: "In checkHostGit (internal/shuttleengine/tenterreach.go), replace the wrapper text \"shuttle: no session starts inside %s, since the host runs its commits under the hub's host git policy: %w\" with wording that names the check, not a cause, such as \"shuttle: no session starts inside %s, since the check that the host can run the git its commits go through failed: %w\". The inner error already names the policy, its directory and the approve line for a missing or unapproved policy, and the busy-machine way forward for a timed-out check (internal/fabricengine/hostgit.go openHostGitUnder). Update the checkHostGit doc comment line on the refusal to match."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/tenterreach.go#checkHostGit
    summary: A tented start in a hub whose worktree root holds no git checkout is now refused with a find-the-git-data error, though tentGuards tolerates such a worktree and no host git runs for it
    fix: "In checkHostGit, before calling fabricengine.CheckHostGit, return nil when dotgit.Read(worktreeRoot) fails with dotgit.ErrNotRepository, as tentGuards does in the same file (tenterreach.go, the checkouts loop); dotgit is already imported there. Add that case to the doc comment's list of starts that are not checked. Unverified: that no production start in a hub runs from a worktree root with no git data; none was found among the launch, open, relaunch, restart and revival paths read."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/tenter.go#RevivalWrap
    summary: The RevivalWrap and launchWithTenter doc comments list the refusals of a revival and a launch and leave out the new host git policy refusal, which for a missing policy does not match tenting.ErrRefused
    fix: "In the RevivalWrap doc comment (internal/shuttleengine/tenter.go), after the line \"A config that does not load, or a start tenter refuses, is an error with the way forward, and nothing is replayed.\", add a line saying that in a hub a host git policy missing or not approved refuses the revival too, naming its directory and how the operator installs and approves it. In the launchWithTenter doc comment in the same file, add the same refusal beside the line \"So is one whose program could reach a guarded socket.\""
---

The diff makes the change the board entry asks for.
A launch, a `lym shuttle open`, a relaunch, a restart into tenter and a revival in a hub each reach `checkHostGit` after the existing check start and before any pane, strand or record write.
The missing-policy refusal is `tenting.HostGitRefusal` from `tenting.ForHostGit`, and the not-approved refusal wraps it over `tenting.ErrRefused`.
No production path installs or approves a policy.
The kept findings are all LOW, so the verdict is APPROVED.

### [LOW] The host git check's wrapper names the policy as the cause of every failure

**Location:** `internal/shuttleengine/tenterreach.go#checkHostGit`
**Issue:** `fabricengine.CheckHostGit` also fails for a timed-out check start, for a tenter that cannot start, when `makeStageDir` cannot make or lock the stage directory, and when `Close` fails after a check that passed.
The wrapper still says the start is refused "since the host runs its commits under the hub's host git policy", which points the operator at the policy when the cause is a busy machine, a binary that cannot run or an unwritable state directory.
The inner error carries the true cause, so the effect is misleading text and no lost refusal.

### [LOW] A worktree root with no git checkout is newly refused in a hub

**Location:** `internal/shuttleengine/tenterreach.go#checkHostGit`
**Issue:** `tentGuards` skips a checkout that holds no git data (`dotgit.ErrNotRepository`), but `openHostGitUnder` fails on it with "find the git data".
In a hub, such a start was allowed before the diff and is now refused under the policy-blaming wrapper.
The diff had to give `TestRevivalLine`'s pane directory a linked checkout to keep its in-hub rows green, which shows the change.
No production start from such a worktree was found, so this is LOW.

### [LOW] Two exported start contracts omit the new refusal

**Location:** `internal/shuttleengine/tenter.go#RevivalWrap`
**Issue:** The `RevivalWrap` doc comment names only a config that does not load and a start tenter refuses as errors that replay nothing.
A missing host git policy is neither, since `tenting.ForHostGit` returns its refusal without `tenting.ErrRefused`.
The `launchWithTenter` doc comment lists each launch refusal and leaves this one out too.
The `checkTenterStart` doc comment and the package doc were updated.

## Focus verdicts

- Start-path coverage: launch, open, relaunch, restart into tenter (`TentingChanged`, `tenterAcceptsRestart`) and revival all reach the check before a session exists.
  A code run (`codeRunConfinement`) never reaches it.
- Refusal aftermath: `reviveRecordingTented` returns before any record write; `open.go` removes the session directory; a refused restart leaves the session running, tells the parent once and retries after `tentingCheckEvery`.
  None of these loops re-prompts a writer.
- Non-policy failures: the prime's own refusal still wins, since `checkStart` refuses the prime before `checkHostGit` runs; the other errors are F1 and F2.
- Errors that are not `tenting.ErrRefused`: a timed-out check keeps the busy-machine way forward in its inner text (F1).
  Each tented launch or revival in a hub makes one further check start, as the change description states.
- Side effects: `CheckHostGit` makes and removes one private stage directory per call under the user state directory, with its own lock, through `os.MkdirTemp`.
  It writes nothing in the worktree or its repository, so the doc comment holds, and concurrent launches cannot collide.
- Guard conditions: skipping on an empty `cfg.BoltDir` and inside a tent matches `tentGuards`.
  The seam passes nil probe paths only in tests; production uses the real `CheckLine` start that `OpenHostGit` makes.
- Tests: the new rows in `TestRunner_StartsSessionsInTenter`, `TestRevivalLine` and `TestHostGit_RunsEachOperationOnTheOwnBranchUnderThePolicy` fail without the change.
  The fixture changes, the policy install and `linkedCheckout`, leave the existing rows testing what their names say.
  The restart path has no row of its own, but it goes through the same `checkSessionStart` that the launch rows hold.
- Prose against code: `docs/overview.md`, `pattern/PATTERN-tent-git-writes.md`, both `doc.go` files, the research preamble and its README entry match the code, apart from F3.

## Rejected

- The `pattern/PATTERN-tent-git-writes.md` "Held by" list leaves out the fabricengine test: that is an omission, not a false statement, and the shuttleengine tests named do hold the start refusal.
