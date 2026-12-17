---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed sentence sat in the tented rule and said nothing of starts at shim, which get the same refusal through the host git policy check; the committed sentence follows the shim line and covers both starts."
  - id: F4
    disposition: fixed-differently
    reason: "The proposed cleanup renames kept over tenter, which does nothing when the two are links of one file and leaves tenter.kept behind; the cleanup removes tenter before the rename."
---

## Changes

- F2: dropped "once" from the docs of `Check`, `CheckLine`, `runCheck` (`internal/tenting/tenting.go`) and `CheckSockets` (`internal/tenting/sockets.go`).
  The self-check found the same claim in `HostGitCheck`'s doc (`internal/fabricengine/hostgit.go`) and in `internal/hubgeom/doc.go`, fixed in a second commit.
- F3: `pattern/PATTERN-tent-git-writes.md` states that a launch or revival in a hub, tented or at shim,
  is also refused under an approved policy whose approval had a layer the machine lacks now.
- F4: `internal/fabricengine/broadhostgit_linux_test.go` restores tenter in a `t.Cleanup` that removes the name at `tenter` and renames the kept copy back.
  No assertion was added, changed or moved, so no red check applies.
  The test ran and passed in tier 1, the subtest included.

Gates passed: `lym gate test --guards` over the changed Go packages, and tier 1 filtered to the host git test.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, "once" left in `hostgit.go` and `hubgeom/doc.go`: fixed.
- fix-code-consistency, LOW, the shim line of the pattern misses the new refusal: fixed (merged with fix-proposal's first finding).
- fix-proposal, LOW, the added pattern sentence covers only the tented case: fixed.
- fix-proposal, LOW, "once" left in `hubgeom/doc.go`: fixed (merged with fix-code-consistency's first finding).

## Disputed

## Deferred

## Rulings
