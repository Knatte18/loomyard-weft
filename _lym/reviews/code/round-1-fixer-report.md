---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed figures (99, 4,435, 31,319) describe HEAD before this round; the other fixes changed doc.go and destroy.go, so the change description states the figures after them: 92, 4,429 and 31,313."
  - id: F3
    disposition: fixed-differently
    reason: "The proposed sentence covers only bookkeeping behind an allowlist entry; allowlisted sites also drop scratch and emptied directories, and hubworkspace_write.go removes stale generated files through a call the guard does not match, so the sentence written covers those too."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed wording leaves out the add that makes a pair (add.go:180) and the owner archive (ownerarchive.go:54), so the bullet names making, tearing down, rebuilding, archiving, handing over and taking over."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposed clause that the rule alone ends the loop is not written, since a failed lock or read ends runRule too; the reader section says every next step is the rule's."
---

# Fixer report, round 1

## What changed

- **F1:** removed the `internal/fabricengine/doc.go` entry from `uncontainedWriteAllowlist` and from `destructiveGuardAllowlist`.
  In `_lym/landing/summary.md`, replaced the `## Design decisions` bullet, and corrected "No code changes" and "No test was run for this change".
  Red-check: with `os.Remove( os.WriteFile(` planted in a doc.go comment, `TestNoDestructiveBypass_FabricengineProductionSource` failed on `os.Remove(`.
  `TestNoUncontainedWrite_FabricengineProductionSource` failed on `os.WriteFile(`.
  The plant was removed and `git status --short` was clean.
- **F2:** updated the figures in the change description.
  doc.go is 92 lines, and the non-test `.go` files of `internal/fabricengine` hold 4,429 lines starting with `//` after indentation and 31,313 lines in all.
- **F3:** added the exception for a file's own removals under `# Guards` in doc.go.
  A comment-line check then rejected a wrapped line in it, so the exception is now one sentence per line, with the same meaning.
- **F4:** dropped the "one caller of `gitrepo.New`" sentence.
- **F5:** rewrote the teardown-lock bullet.
  Read for it: the `lockPairTeardown` and `holdTeardown` callers, `ownerarchive.go`, and the lock acquisitions in `handover.go` and `takeoverwrite.go`.
- **F6:** added the fail-closed line to the `resolvePairWeftBranch` comment.
- **F7:** removed the `# The executor loop` section and moved its facts into the reader, runner registry and locks sections.
  Dropped the stale-reread clause, and removed "the executor loop" from the change description.

`lym loom validate-description` passes.
The tier-0 gate on `./cmd/lym` and `./internal/fabricengine` passed after the last edit.

Commits: f774e683e (F1, F2, F3, F4, F5, F7), 4b9be7d80 (F6), 75b9ae89e (self-check fixes to F3 and F5) and 149fcd4bc (the comment-line repair to F3).

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, MEDIUM, the teardown-lock bullet omits the add that makes a pair: fixed.
- fix-proposal: no findings.
- fix-affected-set, LOW, the same omission in the teardown-lock bullet: fixed, merged with the fix-consistency finding.
- fix-affected-set, LOW, the guard exception does not cover the rooted removal in `hubworkspace_write.go`: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
