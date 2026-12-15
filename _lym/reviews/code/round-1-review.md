---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/tentrecords.go#commitOwnRecordsOnHost
    summary: a failed resolve of LYM_WORKTREE returns routed=false with an error, and every caller overwrites that error with the in-process commit's, so a tented own-records commit silently falls back to writing the records store from the tent
    fix: "In commitOwnRecordsOnHost, return `\"\", true, fmt.Errorf(...)` instead of `\"\", false, fmt.Errorf(...)` when lymcwd.ResolveWorktree fails, so each caller (commitRecordsPathsHeld in commitweftpaths.go, CommitEmptyWithTrailers and both branches of commitWeftLocked in recordsgit.go) skips the in-process commit and returns the error. Keep the doc line that routed is false only with nothing done, which then holds."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/creelcli/smoke_broker_gitshim_test.go#TestSmokeTentedGitReachesTheHostThroughTheShim
    summary: no test drives a records commit through the broker's handler, so a break in Handler.gitFacts' switch to OpenHostRecordsGit/ReadHostRecordsFacts, which would run the records commit against the code worktree and land it on the code branch, goes uncaught
    fix: "Add a subtest to TestSmokeTentedGitReachesTheHostThroughTheShim that, from the tented session it already builds, runs a lym verb that commits a file under the pair's records worktree (for example `lym fabric commit` of an `_lym/` path, which goes through Fabric.Commit's weft commit), then asserts the records branch moved to a commit holding that path, the code branch tip is unchanged, and the daemon's log counts one served `records-commit` operation through the test's existing `served` helper. Unverified: that the smoke harness's tented session can run that lym verb with the committer installed, since main.go installs it only outside testing.Testing() and the session runs the built binary; I did not read the harness's session runner."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/strandbroker/decidegit.go#refuseEmbedded
    summary: a records commit's refusals carry code-shim wording a lym verb's caller cannot act on, both the embedded refusal (the stage reaches…, stage the other paths by name) and RunHostGitOperation's moved-branch text (run the git command again)
    fix: "Give refuseEmbedded the op so a records commit's refusal says the records commit reaches a nested repository or gitlink, with a way forward of removing that repository or gitlink from the records worktree, and fix its doc comment to cover both callers. In internal/fabricengine/hostgitrequest.go RunHostGitOperation, for op.Kind == HostGitRecordsCommit wrap ErrRefMoved with the way forward `run the lym verb again` in place of `run the git command again`."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-tent-git-writes.md#Placement and rules
    summary: the Placement and rules rule still says the broker acts only on the pair's own branch read from the code store's local branches, which the new records commit contradicts
    fix: "In the Placement and rules rule, add that a records commit acts in the records worktree of the caller's own pair, on the records branch of that own branch, and point at the section `The own records commits` for its rules."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:439
    summary: the internal/strandbroker/ line describes the typed git request as the rules on what a stage, commit or reset may reach, leaving out the records commit
    fix: "In docs/overview.md's internal/strandbroker/ line, change `the rules on what a stage, commit or reset may reach` to `the rules on what a stage, commit, reset or records commit may reach`."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md#What changes
    summary: the change description says both PATTERN.md entries name the new operation, but the diff changes only the PATTERN-strand-broker entry
    fix: "In _lym/landing/summary.md's What changes list, replace `PATTERN-strand-broker and both PATTERN.md entries name the new operation.` with `PATTERN-strand-broker, its background and its PATTERN.md entry name the new operation.`"
---

### [MEDIUM] A failed resolve of the tent's own worktree is swallowed and the commit runs in the tent

**Location:** `internal/fabricengine/tentrecords.go#commitOwnRecordsOnHost`

**Issue:** `commitOwnRecordsOnHost` returns `"", false, err` when `lymcwd.ResolveWorktree(LYM_WORKTREE)` fails.
Each caller declares `sha, routed, err := commitOwnRecordsOnHost(...)` and runs `if !routed { sha, ..., err = <in-process commit> }`.
That overwrites the resolve error, so a tented session commits its own records in process on the tent's grants with no sign of the failure.
The function's own doc says routed is false only "with nothing done".
I confirmed the overwrite at `commitweftpaths.go` `commitRecordsPathsHeld`, `recordsgit.go` `CommitEmptyWithTrailers` and both `commitWeftLocked` sites.

### [MEDIUM] The broker handler's records path has no test

**Location:** `internal/creelcli/smoke_broker_gitshim_test.go#TestSmokeTentedGitReachesTheHostThroughTheShim`

**Issue:** `TestDecide` judges records commits over fabricated facts.
The broad host test calls `OpenHostRecordsGit` and `ReadHostRecordsFacts` directly, and its committer stub runs the host operation in process.
No test sends `records-commit` through `Handler.Serve`, where `gitFacts` picks the records worktree's open and read.
If that switch broke, the records commit would stage the records pathspecs in the code worktree and land a commit on the code branch: wrong code on the run's branch.
The existing tier-2 smoke test already drives the code ops through a built daemon, so it is the place for one records row.

### [LOW] Refusal texts for a records commit name steps its caller cannot take

**Location:** `internal/strandbroker/decidegit.go#refuseEmbedded`

**Issue:** A lym verb sends the records commit, so the agent chose neither the git command nor the pathspecs.
The reused embedded refusal still reads "the stage reaches … stage the other paths by name".
`RunHostGitOperation` answers a moved records branch with "run the git command again".
`creelcli.CommitRecordsOnHost` passes both texts straight to the verb's error.

### [LOW] PATTERN-tent-git-writes' Placement and rules rule is stale

**Location:** `pattern/PATTERN-tent-git-writes.md#Placement and rules`

**Issue:** The rule says the broker acts "on the pair's own branch read from its slug and the code store's local branches".
The diff's new section and the updated `PATTERN-strand-broker` bullet now let it act on the records branch in the records worktree, and this rule does not say so.

### [LOW] docs/overview.md omits the records commit

**Location:** `docs/overview.md:439`

**Issue:** The `internal/strandbroker/` line lists the git request's rules for "a stage, commit or reset" only.

### [LOW] The change description overstates the PATTERN.md change

**Location:** `_lym/landing/summary.md#What changes`

**Issue:** It claims "both PATTERN.md entries name the new operation".
After commit `b38f49c` the diff to `PATTERN.md` touches only the `PATTERN-strand-broker` line; the `PATTERN-tent-git-writes` entry is unchanged.

## Rejected

- code-affected-set F4 and F5, and code-correctness finding 2: the same refusal-wording defect, merged into F3.
- Handler's own check: a tented session the broker cannot place, such as an operator's `lym claude run` under tenter, would lose its in-process records commits. Rejected, because that launch sets the tent mark but not `LYM_WORKTREE` (`claudecli/machine.go` sets `confinement.Env = launch.TentEnv`, and only `shuttleengine.tentConfinement` sets `tenting.WorktreeEnv`), so `commitOwnRecordsOnHost` does not route it.
- Handler's own check: the prime refusing every broker git request. Rejected, because no session starts tented in the prime (`PATTERN-tent-git-writes`, tent check section).
- Handler's own check: other records commit sites left in process, such as `pull.go` `commitEmptySnapshot`, `anchormarker.go`, `takeoverwrite.go` and `replay.go`. Rejected, because the parent's Scope ruling lists the routed paths exactly and leaves pulls and other writes to follow-ups.
- Handler's own check: Merge danger `two-way` with blast radius `records`. Kept as written: the new request is additive, the grants stay so a revert restores in-process commits, and what can break is the tented records commits.
- code-scope: no findings; every change traces to the Scope ruling or is forced by a traced change.
