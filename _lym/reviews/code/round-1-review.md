---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: internal/gitshim/run_test.go:23
    origin: handler
    summary: "Tests hand-write stand-ins for repository modules, against PATTERN-test-stand-ins: recordingBroker simulates the strand broker, and two tests write tenting's shim script themselves"
    fix: "Plan card 8 asks for the recording broker, but the constraint wins. (1) In internal/gitshim/run.go, factor what forwardOperations does before broker.Git for one operation (reset target resolution, commit message, hooks, cleanup) into one unexported function returning the strandbroker.GitRequest or an exit status; expose it through internal/gitshim/export_test.go; assert the request rows of TestRun_RunsTheHooksAndForwardsOrPasses against it and delete recordingBroker. Keep the rows that reach no broker (refusal, pass) on gitshim.Run with a dial that fails the test if called. For FailingDial and the TestMain dial, take the error from the real module, by returning creelcli.GitBroker(nil), instead of a hand-written error. Hold the commit -a order (stage before hooks) in internal/creelcli/smoke_broker_gitshim_test.go, with a pre-commit hook that fails unless `git diff --cached --name-only` lists the -a change. (2) In internal/gitexec/realgit_test.go:45 and internal/shuttleengine/tenter_test.go:826, have tenting write the script: call tenting.EnsureGitShimDir(<a literal binary path>) and use the directory it returns, in place of writing tenting.GitShimScriptHeader by hand. realgit_test must call it while XDG_STATE_HOME is the state home the row expects. Unverified: whether the shuttleengine tests run under a hermetic state home, which the parallel TestTentAccount rows need before they call it; TestMain there runs tmuxkit.Main."
  - id: F2
    severity: MEDIUM
    class: design
    location: internal/shuttleengine/tentaccount.go:229
    origin: lens:code-affected-set
    summary: "A tented session's PATH is replaced with the launching lym process's PATH instead of getting the shim directory prefixed to the pane's own PATH"
    fix: "For sessions and revivals, prefix the pane's PATH instead of setting a literal one. Give tenting.Confinement a PATH prefix that LineWithEnv renders as an env word PATH=<quoted shim dir>:\"$PATH\" (unquoted $PATH, so the pane shell expands it), placed in the wrap so tenting.Unwrap removes it and a revival does not stack it. In tentConfinement set env[\"PATH\"] only for a code run; a session gets the prefix and tenting.GitShimDirEnv. Update the expected lines in internal/shuttleengine/tenter_test.go (tentVars) and the fixtures, and the doc comments of sessionPath and internal/shuttleengine/doc.go. This departs from the mechanism of plan card 10, which takes the starting process's PATH, and keeps D1 and the card's own statement that nothing else on PATH moves. Unverified: lineInTenter and every caller of Confinement.Argv for a session start, which I did not read."
  - id: F3
    severity: MEDIUM
    class: design
    location: internal/gitshim/run.go:217
    origin: lens:code-correctness
    summary: "commit -a stages before it can know the commit will be refused, so a refused commit during a conflicted merge leaves conflict markers marked resolved, with lym fabric merge --continue named as the way forward"
    fix: "In internal/gitshim/run.go, before the first operation of a forwarded call that holds both a stage and a commit: (1) refuse with nothing staged when env.AdminDir holds MERGE_HEAD, CHERRY_PICK_HEAD, REVERT_HEAD, rebase-merge or rebase-apply, or its HEAD is detached (dotgit.ParseHead), naming the same way forward the broker's refusal names; (2) read the message with commitMessage before the stage and reuse it, so a missing -F file stages nothing. The list fabricengine reads (inProgressEntries) is unexported: export it or declare the names in gitshim. HEAD on another branch stays caught only by the broker, since the shim does not know the own branch. Add a test row for the merge case, through whatever seam F1's fix leaves."
  - id: F4
    severity: MEDIUM
    class: design
    location: internal/gitshim/run.go:304
    origin: lens:code-correctness
    summary: "core.hooksPath=/dev/null, git's usual way to turn hooks off, fails every forwarded commit with not a directory"
    fix: "In runCommitHooks treat ENOTDIR as an absent hook: `if hook.skipped || errors.Is(err, os.ErrNotExist) || errors.Is(err, syscall.ENOTDIR) { continue }` (syscall is already imported). Add a test row that sets core.hooksPath to /dev/null and expects the commit to go through."
  - id: F5
    severity: MEDIUM
    class: scope
    location: contracts/orchrole/role-beams.md:190
    origin: lens:code-affected-set
    summary: "lym's own instructions still tell tented agents to run git forms the shim now refuses: the archive-tag fetch in role-beams.md and the branch -D repair in shed-template-driver-guide.md:47"
    fix: "In contracts/orchrole/role-beams.md, step 4's move note, say the tag is read from the code store when it is already there (`git rev-parse --verify refs/tags/archive/<slug>/<12 hex>`), and that otherwise the fetch is run from a host shell, since a tented run's fetch is refused. In contracts/stencils/shed/shed-template-driver-guide.md, Stranded-branch exception, say that a tented driver cannot delete a code-store branch and reports the branch and the command for the operator to run from a host shell. Unverified: that an archive tag made on this machine is already in the code store."
  - id: F6
    severity: LOW
    class: design
    location: internal/gitshim/read.go:147
    origin: lens:code-correctness
    summary: "git stage, the builtin synonym of add, passes to the real git in the code store instead of being forwarded"
    fix: "In Read in internal/gitshim/read.go, after the alias loop, rewrite words[0] from stage to add, so the table lookup and the hook-add check both treat it as add. Add a tier-0 row `stage a.go` expecting a stage operation."
  - id: F7
    severity: LOW
    class: design
    location: internal/gitshim/run.go:252
    origin: lens:code-correctness
    summary: "-q on a forwarded commit or reset is accepted and ignored, so the [branch sha] and HEAD is now at lines still print"
    fix: "Add Quiet to gitshim.Operation, set it for -q and --quiet in readCommit and readReset, and in forwardOperations skip writing answer.Stdout when the operation is quiet; the request to the broker stays unchanged. Set Quiet in the expected operations of the -q rows in internal/gitshim/read_test.go."
  - id: F8
    severity: LOW
    class: design
    location: internal/gitshim/read.go:830
    origin: lens:code-correctness
    summary: "checkout -t, checkout --track and switch --track create a branch but are passed"
    fix: "In readBranchSwitch, also refuse when long is --track or a short cluster holds t (ContainsAny(arg, \"bBcCt\")). Add a tier-0 row `checkout -t origin/x` expecting a refusal."
  - id: F9
    severity: LOW
    class: design
    location: internal/gitshim/read.go:413
    origin: lens:code-correctness
    summary: "GIT_LITERAL_PATHSPECS and its siblings are ignored on a forwarded add, so the host globs a pathspec git would have taken literally"
    fix: "Carry GIT_LITERAL_PATHSPECS, GIT_GLOB_PATHSPECS, GIT_NOGLOB_PATHSPECS and GIT_ICASE_PATHSPECS into gitshim.Env in processEnv, and have refuseRedirected refuse a forwarded add when one is set to a true value, as it does the matching flags. Add a tier-0 row."
  - id: F10
    severity: NIT
    class: design
    location: internal/fabricengine/hostgitrequest.go:301
    origin: lens:code-correctness
    summary: "A directory removed while embeddedRepositories walks fails the whole stage"
    fix: "In embeddedRepositories, `continue` when os.ReadDir fails with fs.ErrNotExist; keep returning every other error."
---

### [BLOCKING] Tests stand in for repository modules

**Location:** `internal/gitshim/run_test.go:23`, `internal/gitexec/realgit_test.go:45`, `internal/shuttleengine/tenter_test.go:826`

**Issue:** `PATTERN-test-stand-ins` forbids a hand-written stand-in for a repository module's state, records, config or output.
`recordingBroker` implements `gitshim.Broker`, which `strandbroker.Client` fills in production, and answers for it.
The entry says an interface the module under test declares does not make its fake the module's own.
The other two tests write the shim script that `tenting` alone writes in production.
Card 8 asks for the recording broker; the constraint wins over the card.

### [MEDIUM] The session's PATH is replaced, not prefixed

**Location:** `internal/shuttleengine/tentaccount.go:229`

**Issue:** `sessionPath` builds the value from the starting process's `PATH`, and it is set literally inside tenter, over the pane shell's own `PATH`.
The directory reed's pane prelude prepends is lost unless the launcher had it; only the Claude env file adds it back, for the Bash tool.
A broker-started runner inherits the creel daemon's environment, so that session looks up its engine binary and tools on the daemon's `PATH`.
The fork rated this `BLOCKING`.
I rate it `MEDIUM`: card 10 prescribes the starting process's `PATH`, and I found no daemon start that would have a thinner `PATH` than a pane.

### [MEDIUM] A refused commit -a leaves its stage behind

**Location:** `internal/gitshim/run.go:217`

**Issue:** The update stage is sent first, and `decideGit` applies no HEAD or in-progress rule to a stage.
In a conflicted merge the stage marks conflicted files resolved, markers included, and only then is the commit refused.
Following the refusal to `lym fabric merge --continue` can then commit the markers.
A detached HEAD and a missing `-F` file also leave the stage, where the record's Bound states only the hook-failure case.

### [MEDIUM] core.hooksPath=/dev/null breaks forwarded commits

**Location:** `internal/gitshim/run.go:304`

**Issue:** `os.Stat("/dev/null/pre-commit")` returns `ENOTDIR`, which does not match `os.ErrNotExist`, so the shim fails the commit.
Git reads the same setting as no hook.

### [MEDIUM] Instructions name git forms the shim refuses

**Location:** `contracts/orchrole/role-beams.md:190`, `contracts/stencils/shed/shed-template-driver-guide.md:47`

**Issue:** A tented run following either text is refused.
The `fetch` refusal's way forward, that lym's run fetches, does not bring an archive tag.

### [LOW] git stage is not forwarded

**Location:** `internal/gitshim/read.go:147`

**Issue:** `stage` is in `builtins` and not in `table`, so `git stage -A` in the code store passes, and fails with a raw permission error once the object grant goes.

### [LOW] -q is ignored on forwarded commit and reset

**Location:** `internal/gitshim/run.go:252`

**Issue:** `readCommit` and `readReset` drop `-q`, and the shim writes `answer.Stdout` unconditionally, where git prints nothing.

### [LOW] Tracking checkouts that create a branch pass

**Location:** `internal/gitshim/read.go:830`

**Issue:** D4 refuses the forms of `checkout` and `switch` that create a branch; `-t` and `--track` are not matched.

### [LOW] Pathspec environment variables are ignored

**Location:** `internal/gitshim/read.go:413`

**Issue:** The `--literal-pathspecs` family of flags is refused, but the matching variables are dropped on the way to the host, which then reads the pathspec by glob.

### [NIT] A vanishing directory fails a stage

**Location:** `internal/fabricengine/hostgitrequest.go:301`

**Issue:** Any `os.ReadDir` error fails the stage, including a directory a concurrent build removed after the listing.

## Rejected

- `embeddedUnder` drops the pathspecs for `add -u <paths>`: card 4 prescribes the whole tree for `Update`, and a plain `add` of the other paths by name still works.
- The in-progress refusal offers `git reset --hard`: card 5 prescribes it, and `PATTERN-refusal-way-forward` binds the webster, shed and loom packages only.
- `decide_test.go` builds `fabricengine.HostGitFacts` by hand: it is the typed input of the rule under test, which the record's tier-0 table needs, and no behaviour of `fabricengine` is simulated; a stricter reading of `PATTERN-test-stand-ins` would differ.
- `read_test.go` fakes `Lookups`: `gitshim` itself fills that seam in production.
- The new host test omits the held remote-refs lock and symlinked `index` rows: `broadhostgit_linux_test.go` holds both.
