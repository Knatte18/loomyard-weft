---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    carries: F1
    location: internal/gitexec/runner.go:262
    summary: A process a confined git starts can still forge the runner's answer line through the shell's stdout in /proc, so a stage can pass the post-add gitlink check while its add still runs. Neither ruling on this finding is built at HEAD.
    fix: "Build what the two rulings ask. The parent's, the later one, says: \"Take (b): run the stage adds (StageIntoIndex, StageUpdateIntoIndex, in stageThroughCopy and the records stage) through their own wrapped tenter start, so the end of that start marks the add's end; a stage step may start tenter twice, every other step once.\" The arbiter's says: \"Runner makes a fresh random secret for each shell start and writes it as the first line on the shell's stdin, before the ready line; the shell reads it into an unexported variable, never in argv, the environment or a file; every request line and every answer line carries it; the shell exits non-zero on a request line without it, before running any script, and the host treats an answer without it as a broken runner\". They differ on the stage adds alone, where the later parent ruling governs; the secret covers every answer and is not withdrawn. (1) internal/fabricengine/hostgit.go: gitexec.RunWrapped no longer exists, so add a HostGit method that makes a second runner with gitexec.NewRunner(h.confinement.Wrap, h.confinement.KeptEnv, h.worktree, h.stageDir, h.confinement.StartLimit()), runs the add on gitrepo.NewThroughRunner(h.worktree, thatRunner), and joins the add's error with that runner's Close. Close waits for the start to exit. Use it for the add in stageThroughCopy, reached from Stage and StageUpdate, and for StageIntoIndex in treeOverTip (internal/fabricengine/hostrecords.go). Each Close must return before the refuseGitlinks that follows. Leave h.runner running during the add: under the freeze verb a fresh hold refuses on the index.lock stageThroughCopy holds, while one that shares a live hold skips the directories already searched. (2) internal/gitexec/runner.go: build the secret as the arbiter words it, in runnerScript, startOnce and exchange. (3) Runner's doc comment: state, as the arbiter asks, that the secret relies on the kernel refusing a git's child the shell's memory, as Yama's ptrace_scope of 1 or more does, and on tenter's PID namespace for the kill. (4) Extend NoProcessAConfinedGitLeavesOutlivesThatGit's test in internal/fabricengine/broadhostgit_linux_test.go, or the runner test in internal/gitexec/wrapped_unix_test.go, so that a git's child writing a forged answer to the shell's /proc fd 1, and one writing a forged request to its fd 0, each make the step fail. (5) Correct the start count in the HostGit doc, OpenHostGitFor's doc, internal/fabricengine/doc.go and _lym/landing/summary.md. In the summary also drop the claims that NewConfined keeps its behaviour and that TestRunWrapped_StartsGitThroughTheWrapperWithLymsOverrides gains a case, since both names are gone. Unverified: whether any confined git other than a stage's add can start a program."
  - id: F2
    severity: MEDIUM
    class: decision
    carries: F3
    location: _lym/landing/summary.md#Measurements
    summary: The acceptance line asking for internal/fabricengine within 30 s still has no after figure from a passing run of the current code. The parent has since allowed one such run, once the review rounds are done.
    fix: "Leave the figures as they stand and defer to the run's parent, who holds this finding. The arbiter ruled: \"Accept the gap: the 30 s line stays without a passing after figure, no further measurement run is made\". The parent ruled later: \"Allow one foreground lym gate test --host local --tier 2 ./internal/fabricengine on the final head as the after figure, run once the review rounds are done; no other repeats.\" Do not make that run during the review rounds. Once it is made, its figures replace the After column and the text that calls it a failing run of earlier code."
prior:
  - id: F1
    status: open
  - id: F2
    status: resolved
    answer: "asRefusal maps a FreezeRefusedError whose output tenting.RefusesPolicy recognises, and openHostGitAt passes its start error through it. The key, \"run tenter approve\", is in tenter v0.10.0's not-approved, unreadable-approval and dropped-layer refusals (internal/approval/check.go). This is the path the parent ruled: \"map a refused runner start under the freeze verb to tenting.HostGitRefusal in openHostGitAt and asRefusal, keyed on tenter's actual refusal text; no extra tenter start\"."
  - id: F3
    status: open
  - id: F4
    status: resolved
    answer: "The lease is taken before OpenHostGit. lockHostFile suspends the runner before it waits for the records write lock or the correspondence lock, and the reset suspends it before the records push."
  - id: F5
    status: resolved
    answer: "startOnce kills a shell not ready within the start limit and returns an error matching tenting.ErrCheckTimedOut, which openHostGitAt turns into the retry refusal."
  - id: F6
    status: resolved
    answer: "runnerStartError names the runner's start and its directory, and unwraps to the cause."
  - id: F7
    status: resolved
    answer: "Run stats cwd on the host and returns the raw error for a missing directory or a file."
  - id: F8
    status: resolved
    answer: "endUnfrozenShell ends a shell outside the verb at the first Run after a start registers, and a test row covers it."
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
---

# Code review, round 2

Tier 0 of `gitexec`, `gitrepo` and `tenting` passes, and so do the tier 1 runner, plumbing and host git policy tests I selected there.
I did not run `internal/fabricengine`, whose one remaining measurement run the parent keeps for the final head.

### [BLOCKING] A git's child can still end a stage's add early in the host's eyes

**Location:** `internal/gitexec/runner.go:262`

**Issue:** `exchange` takes any line reading `<name> <status>` on the shell's stdout as the end of that git, and `runnerScript` carries no secret.
I ran a minimal shell of the same shape: a grandchild wrote `git-run-1 0` to `/proc/<shell pid>/fd/1`.
The reader got that line before the child had ended.
I did not drive it under the real host git policy, which grants `/proc` read.

The kill that ends leftovers runs only after the git ends, so it does not stop a process that answers while its git still runs.
In `stageThroughCopy` the host then goes on to `refuseGitlinks` and `replaceIndex` with that process alive.
It can write `git-run-N.out` for the next request and forge that answer too, so the gitlink check reads an empty listing.
`treeOverTip` in `internal/fabricengine/hostrecords.go` has the same gap between its add and its check.
PATTERN-tent-git-writes asks for a gitlink refusal after the add, and the decision record says no process a git leaves behind outlives that git.

### [MEDIUM] The 30 s line has no after figure from the current code

**Location:** `_lym/landing/summary.md#Measurements`

**Issue:** The After column still comes from a failing run of earlier code, and the summary says so.
The parent holds this finding, and no added entry settles it, so it stays open until the run the parent allowed is made.

## Focus answers

- **Forged answers:** a defect, carried above.
- **A refused policy:** a missing policy is refused by `ForHostGit` before any start.
  An unapproved one gets `HostGitRefusal` both outside the freeze verb, by exit status, and under it, by tenter's text.
  The test feeds a real tenter refusal to `asRefusal`.
  It does not run the verb, since a `go test` binary runs no git under it in `fabricengine`.
- **Lock waits under a held start:** the waits F4 named are settled.
  Two fetches still wait for the code store's remote-refs lock with the runner started:
  `fetchHostParent` in `internal/fabricengine/hostmerge.go`, and `remoteOnlyCommitsOf`, reached from `HostResetOwnBranch`.
  The records pull ends the shell before the same wait.
  I found no lym verb in a tent that takes that lock on the code store, and PATTERN-tent-git-writes refuses those that would.
  It is below `BLOCKING`, so this incremental round raises no finding.
- **Failure behaviour against one start per git:** the ready bound, the start error, the working directory check and the late freeze are correct and documented.
