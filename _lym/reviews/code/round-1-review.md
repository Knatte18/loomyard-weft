---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/planglyph/repo.go#runQuarryGit
    summary: A runner failure that is not a git rejection, such as a freeze refusal, is lost inside quarry, so Delta can succeed with a file's changes silently missing, and a refusal or floor error on a repository or revision check reads as a quarry outage that postbatch degrades instead of stopping on.
    fix: "In internal/planglyph/repo.go, replace the stateless runQuarryGit with a per-open runner that remembers the first error gitexec.Run returns that is not a *gitexec.GitError (errors.As), such as *gitexec.FreezeRefusedError, the *toolfloor.FloorError or an exec error: a small unexported type holding that error behind a sync.Mutex (whether quarry calls its runner concurrently is unverified), with a run method of GitRunner's signature and an accessor for the kept error. Have openRepo build one per call and pass its run method to quarry.WithGitRunner, and add a sibling used only by Delta and EncloseAt that also returns the runner so they can read the kept error; openRepo's other callers run no git, so their signature need not change. In Delta (internal/planglyph/delta.go), after repo.DeltaGit returns, success or failure, return the kept error when one is set, wrapped with %w under the existing \"planglyph: delta %s..%s\" prefix and not with ErrQuarryUnavailable, so runplan/postbatch.go:363-366 stops the batch on it as it does for the floor error; a DeltaGit answer is never returned beside a kept error, since quarry skips an entry whose blob read failed (quarry v0.7.0 quarry/delta.go readRefusal). Do the same in EncloseAt with an \"planglyph: enclose at %q\" prefix. A bad revision stays a *GitError, so TestRealGitDelta's bad-revision subtest still reads ErrQuarryUnavailable. Update Delta's doc comment to say any runner failure other than git's own rejection is returned as itself; CheckFloor's call in Delta may stay or go, as the kept error now also carries the floor error. Add a row to the planglyph tests only if a runner failure can be forced without a stand-in for gitexec; otherwise name the gap in the change description."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gitexec/gitexec.go:236
    summary: CheckFloor's own doc comment still says it is exported so a git spawn outside the exec core checks too, which no caller does any more and which the reworded sentence in internal/gitexec/doc.go no longer says.
    fix: "In internal/gitexec/gitexec.go, replace the line \"// It is exported so a git spawn outside the exec core checks too.\" above CheckFloor with \"// It is exported for a caller whose own error path would hide the floor error.\", matching internal/gitexec/doc.go:13. If F1's fix drops Delta's CheckFloor call and CheckFloor is left with no caller outside gitexec, unexport it instead and drop the sentence in both places."
---

### [MEDIUM] Runner failures other than git's own rejection are lost or misread inside quarry

**Location:** `internal/planglyph/repo.go#runQuarryGit`, with its effect in `internal/planglyph/delta.go#Delta` and `internal/planglyph/repo.go#EncloseAt`.

**Issue:** Before this change quarry's own exec could not be refused; `gitexec.Run` can now return `*FreezeRefusedError` while a tented start holds a git lock or its hold times out (`internal/gitexec/doc.go`, Tented starts).
quarry v0.7.0 handles a runner error in three ways, none of which keeps it.
On `rev-parse --show-toplevel` it reports `ErrNotARepository` and on `VerifyRevision` an `*UnknownRevisionError` (quarry `internal/gitsrc/gitsrc.go:42-44,84-86`); `Delta` wraps both, and a failed `ChangedPaths` too, in `ErrQuarryUnavailable` with `%v` (`delta.go:45`), and `runplan/postbatch.go:363-366` then degrades the scope guard to a notice and lets `BindHandles` report every declared bind as a mismatch instead of stopping as it does for the floor error.
On a per-file `show rev:path` quarry turns the failure into a `DeltaEntry.Refusal` and skips the entry (quarry `quarry/delta.go` `deltaEntryForChange`, `readRefusal`), and nothing in lym reads `Refusal`, so `Delta` succeeds with that file's symbol changes missing: the scope guard, binding and drift then judge an incomplete delta with no error.
`EncloseAt` reports a refusal, and a git below the floor, as not-a-repository inside `ErrQuarryUnavailable`.
Delta's comment covers only the floor case of this.

### [LOW] CheckFloor's doc comment still describes a spawn outside the exec core

**Location:** `internal/gitexec/gitexec.go:236`

**Issue:** The line reads "It is exported so a git spawn outside the exec core checks too."
The diff reworded the matching sentence in `internal/gitexec/doc.go:13` and routed quarry's git through `gitexec.Run`, so the function's own doc now disagrees with the package doc and with its one caller, `Delta`.

## Rejected

- Missing `Root-Cause:` trailer (raised as a note by code-affected-set): the board entry asks to adopt quarry's new runner option and close a Bound the earlier run accepted and documented, not to fix a defect in lym's logic, so the rubric's bug-fix trailer rule does not apply.
- Merge danger: `two-way` holds, since the diff changes no record or board format, no config meaning, deletes nothing and pushes nothing; `planglyph` names the module whose answers the change alters, and its consumers break only through those answers.

## Focus notes

- Behaviour under the overrides: compared with quarry's `ExecGit`, the runner adds lym's hooks path, `core.fsmonitor=false`, `diff.ignoreSubmodules=all`, `--no-ext-diff --no-textconv` on `diff` and `show`, neutralised repository-scope filters and drivers, and strips `GIT_DIR`, `GIT_WORK_TREE` and `GIT_OPTIONAL_LOCKS`.
  A repository that relies on a repository-scope clean filter can now report a working-tree file as changed, or fail a required filter, and a gitlink change drops out of `git diff`.
  That is the override set the board entry asks quarry's git to take, the same every other lym git call takes, and quarry's delta parses source files, not gitlinks, so it is no defect.
- The new subtest is not vacuous: under quarry's default exec the working-tree diff of a stat-dirty tracked file asks the configured fsmonitor and runs the clean filter, and the runner's overrides turn both off.
  Neither the test nor the change description claims to exercise the freeze, which does not run under go test.
- Scope: `openRepo` is the only `quarry.Open` call in lym's non-test code, and the v0.7.0 bump changes only the runner seam in the sources lym uses (`gitsrc.go`, `quarry/delta.go`, `enclose.go`, `repo.go`, `doc.go`).
