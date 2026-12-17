---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/tenting/missinglayer.go#StartThroughReplacement
    summary: The Goal asks to fix the cause, but the cause, tenter's namespaces probe mounting its own binary by the name /proc/self/exe gives, stays as it is; the diff starts tenter again only on the starts lym waits on, so a pane launch or revival can still be refused in the same window.
    fix: "Leave the code in place and defer this finding to the run's parent, since the probe lives in the tenter module (github.com/Knatte18/tenter v0.10.0, cli/namespace_linux.go runNamespacesProbe), outside this repository and the fixer's write surface. The parent either rules that starting tenter again in lym's waited starts meets the Goal's \"fix that cause\", or files a board note for a tenter probe that does not depend on the binary's path, which would also cover pane starts (internal/claudecli/machine.go launch through Confinement.Argv)."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/tenting/tenting.go#runCheck
    summary: runCheck's doc opens with "starts tenter under c once" and closes saying a refused start is made again; Check, CheckLine (tenting.go) and CheckSockets (sockets.go) still say they start tenter once, though each now goes through the retry.
    fix: "In internal/tenting/tenting.go, change runCheck's first doc line to \"runCheck starts tenter under c from dir, running checker with checkerArgs, within c's time limit.\" and drop \"once\" from the opening lines of Check and CheckLine; in internal/tenting/sockets.go drop \"once\" from CheckSockets' opening line. Each then reads true with runCheck's own last line, which already states the new start after a replaced binary."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-tent-git-writes.md:143
    summary: The launch and revival rule still names only a host git policy missing or not approved, while CheckHostGit now also refuses a launch or revival under an approved policy whose approval had a layer the machine lacks now, with a text of its own; docs/overview.md was updated for this case and the pattern background was not.
    fix: "In pattern/PATTERN-tent-git-writes.md, after the line \"naming its directory, the copy and `lym tenter approve`; lym installs and approves no policy itself.\", add the line \"An approved policy whose approval had a layer the machine lacks now refuses it too, under a refusal that names the layer and the machine's repair.\""
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/broadhostgit_linux_test.go#TestHostGit_RunsEachOperationOnTheOwnBranchUnderThePolicy
    summary: The new subtest AReplacedBinaryIsStartedAgainAndAMissingLayerIsNamed renames the test's tenter copy away and restores it only on its last line, so a t.Fatal in writeStart leaves tenter as the script or missing and every later subtest fails for a reason of its own; the closing os.Rename of two hard links of one inode is a no-op that leaves tenter.kept behind.
    fix: "In the subtest, right after the os.Rename(tenter, kept) that succeeds, register t.Cleanup(func() { if err := os.Rename(kept, tenter); err != nil { t.Error(err) } }) and delete the trailing os.Rename(kept, tenter) block. Renaming kept over tenter replaces whatever writeStart left at tenter, script or hard link, and removes the tenter.kept name either way."
---

### [MEDIUM] The probe that causes the refusal is worked around, not fixed

**Location:** internal/tenting/missinglayer.go#StartThroughReplacement
**Issue:** The root cause the commit's `Root-Cause:` trailer names is supported: tenter v0.10.0's `runNamespacesProbe` reads `/proc/self/exe` and clones that path, and a renamed-over binary reads as `<path> (deleted)`, which cannot be mounted.
The timing also holds: a reed watchdog of the `sbone` hub logged `its binary was replaced` at 20:18:58.291 UTC, 258 ms after the refusal.
The Goal asks to fix that cause.
The diff starts tenter again from every check start and from the git runner, which covers the brokered commit.
The probe is unchanged, though, and a session's own start in a pane is still exposed, as the change description says.
The probe lives in another module, so whether the retry is enough is the parent's call.

### [LOW] runCheck, Check, CheckLine and CheckSockets still say "once"

**Location:** internal/tenting/tenting.go#runCheck
**Issue:** `runCheck`'s doc contradicts itself: it opens with "once" and ends by saying the start is made again.
The three exported checks that run through it repeat "once".

### [LOW] The pattern's launch rule misses the new refusal

**Location:** pattern/PATTERN-tent-git-writes.md:143
**Issue:** The diff adds a bullet for host git operations.
The launch and revival rule a few lines later still names only a missing or unapproved policy, though `CheckHostGit` gives launches and revivals the new refusal too, as `docs/overview.md` now says.

### [LOW] The new subtest restores tenter only on success

**Location:** internal/fabricengine/broadhostgit_linux_test.go#TestHostGit_RunsEachOperationOnTheOwnBranchUnderThePolicy
**Issue:** Later subtests share the same tenter copy.
A failure inside `writeStart` stops the subtest before its last line restores the copy, so those subtests fail for a reason of their own.
The repository's Go testing rule prefers `t.Cleanup` here.

## Rejected

- The shuttleengine comments that describe only the refusal of a missing or unapproved policy (`doc.go`, `tenter.go`, `tenterreach.go`, `gitshimstart.go`) are still true, so they are not a separate finding. F3 covers the rule document, which is the source.
- The test runs both `OpenHostGit`, which starts the gitexec Runner, and `CheckHostGit`, which goes through `CheckLine`. The brokered commit's path (`OpenHostGitFor` with no check start, then the Runner's first start) shares the Runner start that `OpenHostGit` drives. Both calls fail without the retry, so the coverage is enough.
- The research report's body still says the cause is not established. `PATTERN-research-preamble` asks a change acting on a study to update only the preamble and the index entry and to leave the rest as it was, and the diff does exactly that.
