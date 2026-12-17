---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: handler
    location: internal/gitexec/runner.go:262
    summary: A process a confined git starts can forge the runner's answer line through the shell's stdout in /proc, so the host acts before that git ends and its leftovers outlive it past the host's post-add gitlink check.
    fix: "The answer channel cannot be made safe from inside the confinement: the shell's fd 1 is reachable via /proc/<shell pid>/fd/1 (grants.yaml grants /proc read, and Landlock does not restrict pipefs), and a git's child finds the shell as its git's parent. Offer the parent two choices. (a) Accept the gap: a process started by a confined git (the policy's own example is a filter an embedded repository's config names) can answer \"git-run-N 0\" early. The host then reads its git-run-N.out and goes on while that git and the process still run. In stageThroughCopy (internal/fabricengine/hostgit.go) that process can pre-write git-run-(N+1).out and forge the next answer, which passes the after-add refuseGitlinks. It can then change the index copy before replaceIndex. (b) Restore an end-of-git signal no confined process can write for the add of a stage: run StageIntoIndex and StageUpdateIntoIndex, in stageThroughCopy and in the records stage in internal/fabricengine/hostrecords.go, through their own wrapper start with gitexec.RunWrapped and h.confinement.Wrap. The start's exit and the end of its PID namespace then mark the add's end. A stage step would then start tenter twice, so the acceptance line on one start would need the parent's amendment. Unverified: whether any other confined git a host step runs can start a program, given the overrides in gitexec's confinedArgs."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/fabricengine/hostgit.go:143
    summary: Under tenter's freeze verb, a missing or unapproved host git policy at OpenHostGit, OpenHostRecordsGit or OpenHostGitFor (every kind but a stage or a commit) now fails as a *FreezeRefusedError with no args. It no longer gets the HostGitRefusal that PATTERN-tent-git-writes requires.
    fix: "In openHostGitAt (internal/fabricengine/hostgit.go), map a failed host.runner.Start() to tenting.HostGitRefusal(h.confinement.ConfigDir) for the freeze case as well. tenting's refusedStatus 125 equals gitexec's freezeRefusedStatus 125, so Runner.endedShell (internal/gitexec/runner.go:182) returns &FreezeRefusedError for a refused tenter start under the verb, and asRefusal maps only a *GitError with ExitCode == tenting.RefusedExitStatus. Extend HostGit.asRefusal to also map an errors.As *gitexec.FreezeRefusedError whose Stderr holds tenter's refusal of the policy; tenter's refusal line is unverified, so read it from tenter v0.10.0's approval refusal before keying on it. Or make the open's refusal check a start outside the freeze verb, as checkHostGitStart did. The second path adds a tenter start per step, which the acceptance line forbids, so prefer the first."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md#Measurements
    summary: The acceptance line asking for internal/fabricengine within 30 s from one after run is not shown met. The one allowed after run failed and ran code before c0798138 changed the kill line. The per-test figures therefore come from code the range has since changed, and the record allows no further repeats.
    fix: "Leave the code and the summary's figures as they stand and defer to the run's parent. The parent either allows one more foreground `lym gate test --host local --tier 2 ./internal/fabricengine` on HEAD as the after figure, or accepts the 30 s line as unmeasured on the current code."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/webstercli/reset.go:129
    summary: The runner's start, made at OpenHostGit, holds tenter's freeze on the session's start for the step's whole life. The webster reset then waits, unbounded, on the state-mutation lease at reset.go:156, which webster verbs inside the frozen session take. A session-side holder then never releases it, and both hang.
    fix: "In websterCLI.reset (internal/webstercli/reset.go), take the state-mutation lease (acquireLease(c.geom.ScratchDir)) before fabricengine.OpenHostGit(c.hostReset). c.geom.ScratchDir is set before the host branch, so take the lease with AcquireStateMutationNoFollow when c.hostReset is set. Keep its release on every return path, as the existing mutateHeld handling does. Unverified: whether a tented process takes the records write lock that onHostFabric's lockHostRecords (internal/fabricengine/hostmerge.go) waits for after OpenHostGit. If one does, open the HostGit there after that lock as well."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitexec/runner.go:158
    summary: The open's start has no time bound. startOnce blocks on the ready line with no deadline, where the replaced CheckLine check start was bounded and checkHostGitStartUnder turned its timeout into a retry refusal.
    fix: "In Runner.startOnce, bound the wait for the ready line with a timer. On expiry, kill r.cmd.Process, call endedShell, and return an error that wraps tenting.ErrCheckTimedOut so checkHostGitStartUnder's way forward applies. Inject the bound as a Runner field set by NewRunner's caller, not as a package variable. Use the tenting Confinement's check limit: confirm the exported name of tenting's checkTimeout before reusing it, since it is unexported in internal/tenting/tenting.go."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitexec/runner.go:111
    summary: "A runner's start error names the wrong git command or none. r.broken keeps the first caller's args for every later Run, and Start passes nil args, so the error renders as `git : exit 125` or `git : not run`."
    fix: "In Runner.start, store a start failure in r.broken as an error that names the runner's start, not a git command. Wrap it as fmt.Errorf(\"gitexec: start the git runner in %s: %w\", r.dir, err), keeping errors.As reachability of the *GitError and *FreezeRefusedError inside. Make Start and Run return that wrapped error."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitexec/runner.go:232
    summary: A cwd git cannot enter now returns *GitError{ExitCode 126} from the script's `cd -- cwd || exit 126`. RunWrapped returned the raw start error, so gitrepo.run now reads it as git exiting 126 with a nil error.
    fix: "In Runner.Run, before building the script, stat cwd on the host with os.Stat. Return the raw error when it is missing or not a directory, as RunWrapped's start with cmd.Dir = cwd did. Keep the script's cd for the confined view."
  - id: F8
    severity: LOW
    class: design
    origin: handler
    location: internal/gitexec/runner.go:135
    summary: The freeze decision is made once per runner at its start, where RunWrapped made it per git. A git_check start registering during a host step leaves that step's later confined gits unfrozen.
    fix: "Document the once-per-runner decision in Runner's doc comment and in internal/gitexec/doc.go's Runner paragraph. Or, in Runner.Run, re-run gitCommandLine's registration check (startRegistered) when r.frozen is false. If a start has registered since, end the shell with Close semantics and restart it under the verb before the request."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gitexec/doc.go:120
    summary: "The added line \"Each git gets only the extra variables a start of the wrapper would pass on\" holds only when NewRunner gets a non-nil keptEnv; with nil every entry passes."
    fix: "Reword the doc.go line to: \"Each git gets the entries of its extra variables that the Runner's filter keeps, such as those a start of the wrapper would pass on.\""
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gitrepo/gitrepo.go:68
    summary: "The wrapped field's comment says it \"keeps\" RunWrapped's contract, but NewThroughRunner sets it to Runner.Run. That contract filters extra variables, needs shell variable names and fails every run once the shell is broken."
    fix: "Change the comment to: \"It takes gitexec.RunWrapped's arguments and answers as RunWrapped does: stdout, and a *gitexec.GitError for a non-zero exit.\" Drop the claim that it keeps the whole contract."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/tenting/grantssections.go:1
    summary: The file header and the grantsSections doc still say they serve an agent's start, while ForHostGit now reads the host git policy's env.keep through readGrantsSections.
    fix: "In internal/tenting/grantssections.go, reword the file header and the grantsSections type doc. Name the sections a start of lym's under a grants file acts on: an agent's start, and a host git child for env.keep. Drop the phrase that limits them to an agent's start."
---

### [BLOCKING] A confined git's child can forge the runner's answer and outlive its git

**Location:** `internal/gitexec/runner.go:262`

**Issue:** The host takes a git's end from a line the shell writes on its stdout, the answer pipe.
Inside the confinement, any process a git starts can open `/proc/<shell pid>/fd/1` and write that line itself:
the host git policy grants `/proc` read, and the shell is the parent of the git, since the request script ends in `exec git`.
That process can write `git-run-N 0` while its git still runs.
The host then reads `git-run-N.out` and goes on.
The process can also pre-write `git-run-(N+1).out` and forge the next answer.
The after-add `refuseGitlinks` in `stageThroughCopy` then passes, and the index copy can still change before `replaceIndex`.
The record's decision says no process a git leaves behind outlives that git.
The change description names this same threat: a leftover changing the stage's index copy after the host's gitlink check.
`PATTERN-tent-git-writes` requires a stage to refuse a gitlink before and after the add.
Exit statuses were unforgeable with one start per git, so this widens what the confinement allows,
which the entry says stays as it is.
No fix inside the protocol holds, since every descriptor of the shell is reachable the same way.
That leaves a choice between the entry's one-start line and the narrower reach, so the finding goes to the parent.

### [BLOCKING] A refused policy under the freeze verb loses the host git refusal

**Location:** `internal/fabricengine/hostgit.go:143`

**Issue:** For every kind but a stage or a commit, the open now makes the runner's start in place of the unfrozen `CheckLine` check.
In production a tented session registers a git_check start, so that start runs under tenter's freeze verb.
A refused policy exits 125, the freeze verb's refusal status, so `endedShell` returns `*FreezeRefusedError` with nil args.
`asRefusal` does not map that error, so the caller gets "git : not run, `lym tenter freeze` refused it" in place of `tenting.HostGitRefusal`.
`HostGitRefusal` names the copy and `lym tenter approve`, as `PATTERN-tent-git-writes` requires.
Tests miss this, since under `go test` the lym binary is the test binary and no git runs under the verb.

### [MEDIUM] The 30 s acceptance has no after figure from a passing run of the current code

**Location:** `_lym/landing/summary.md#Measurements`

**Issue:** The change description says the after figures come from a failing run of the code before the last commit.
It says the package was not measured again after `c0798138` changed the runner's kill line.
The record allowed one more after run and no further repeats, so the fixer cannot close this without the parent.

### [MEDIUM] The step-long freeze hold spans the webster reset's lease wait

**Location:** `internal/webstercli/reset.go:129`

**Issue:** `OpenHostGit` now starts the runner at once.
Under the freeze verb the runner holds the session's start frozen until `Close`, where one start per git held it only while each git ran.
The reset then blocks on the state-mutation lease (`lock.AcquireWriteLock` via `runplan.AcquireStateMutationNoFollow`).
Webster verbs in the session take that lease (`verifygate.go:394`, `runlevel.go:430`).
A frozen session process that holds it never releases it, so the host and the session hang.

### [LOW] The runner's start has no time bound

**Location:** `internal/gitexec/runner.go:158`

**Issue:** The replaced `CheckLine` start was bounded, and its timeout led to a retry refusal.
The runner waits for its ready line with no bound.

### [LOW] Start errors name a git command that did not fail, or none

**Location:** `internal/gitexec/runner.go:111`

**Issue:** `r.broken` keeps the first caller's args for every later `Run`, and `Start` passes nil args.

### [LOW] A cwd the script cannot enter reads as git's exit 126

**Location:** `internal/gitexec/runner.go:232`

**Issue:** `RunWrapped` returned the raw start error for a bad cwd.
The runner returns a `*GitError` that `gitrepo.run` takes as git's own exit.

### [LOW] Freeze is decided once per runner

**Location:** `internal/gitexec/runner.go:135`

**Issue:** `gitCommandLine` runs only at the runner's start, so a git_check start that registers mid-step does not freeze later gits.
Neither the Runner doc nor `gitexec/doc.go` says so.

### [LOW] gitexec doc overstates the environment filter

**Location:** `internal/gitexec/doc.go:120`

**Issue:** With a nil keptEnv, every extra variable passes, contrary to the new sentence.

### [LOW] The wrapped field's comment claims RunWrapped's whole contract

**Location:** `internal/gitrepo/gitrepo.go:68`

**Issue:** `Runner.Run`'s documented differences break the claim.

### [LOW] grantssections.go still describes an agent's start only

**Location:** `internal/tenting/grantssections.go:1`

**Issue:** `ForHostGit` reads env.keep through it now, for a host git child.

## Rejected

- The record's "PID 2" against the code's `[ "$PPID" = 1 ]` test: no finding.
  Tenter's init forks the program from a multithreaded Go process, so the shell is never PID 2.
  Commit bad4b2fc0 states that reason accurately, and the record's intent, killing only in tenter's own PID namespace, is built.
  Lym or its parent running as PID 1 in a container does not change the shell's parent, which is tenter's restricted child.
  The shell would read PPID 1 outside tenter's namespace only if that child died before the shell started,
  and Landlock's signal scope, which tenter sets, then keeps `kill -1` inside the domain.
- `NoProcessAConfinedGitLeavesOutlivesThatGit`: no finding.
  Without the kill line, the `sleep` lives on and the probe exits 1 after 5 s, so the subtest fails.
  The skip applies only where tenter reports the namespaces layer not enforced, where the record says behaviour is unchanged.
- git-run-* names colliding in the stage directory: no finding.
  Each HostGit makes its own `stage-*` directory with `os.MkdirTemp`, and its other files are named `index` and the commit index, so no name collides.
- Close against removal of the stage directory: no finding.
  `HostGit.Close` ends the runner before `removeStageDir`, and `Runner.Close` returns nil for a broken or never-started shell.
