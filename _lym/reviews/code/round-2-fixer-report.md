---
dispositions:
  - id: F1
    disposition: to-parent
    reason: "F1 asks that internal/boardengine's tier1 git_calls, as lym gate report gives them, be 2,691 or fewer (half of the board's 5,382). This round cut them from 4,799 to 4,090 without dropping a check, and the rest is not reachable by rearranging test fixtures. A per-test census of the 4,090 gives 2,046 calls run by the code under test and 2,042 by fixtures. The hub template builds (543) and the fixtures of the one shared eight-pair reconcile hub (539) alone, added to the 2,046, give 3,128. Reaching the bar therefore takes dropping scenarios, and so checks, or changing production code or the hub builder, which are beyond this finding's site. Your call: accept 4,090 (a 24% fall, not the half the task asks for), or keep the bar and say which of those may be given up."
---

# Fixer report, code round 2

## Changes

F1, partly: tier1 git calls of `internal/boardengine` fell from 4,799 to 4,090, all from fixtures (2,753 to 2,042).
The latest `lym gate report` row reads 4,090, measured 2026-12-19T13:29:14 on the tree of the second commit's code.

- `e1f4d9cc1`:
  - `gitkit.CommitOnBare` writes its commit with one `git fast-import` in place of a clone, a commit and a push.
    It no longer runs the bare repository's hooks, and every package that calls it gets the change.
  - The owner write's fixture (`newOwnerFixture`) is built once per binary for each prime owner and copied.
  - The run-scope reconcile case copies the registered two-pair hub.
  - `docs/research/test-git-call-sources.md`, `docs/research/README.md` and `_lym/landing/summary.md` give 4,090 and these causes.
- `2346c0cec`: the owner template's origin URL is written with forward slashes, so a copy can repoint it on Windows.

No assertion was added, changed or moved, so there was nothing to red-check and no `Loosened-Check` line.

Verification:

- `lym gate test --tier 2` over the other packages that call `CommitOnBare` (`fabriccli`, `fabricengine`, `shedengine`, `driftcli`, `pairteardown`, `loomcli`, `adoptcli`) passed, 3,609 tests.
- `lym gate test --guards` passed before each commit.
- `lym gate test --tier 1 ./internal/boardengine` passed on the final code, 1,406 tests.
- No Windows run was made.

## Self-check

- fix-code-correctness, MEDIUM, the copied owner fixture's origin URL is not repointed on Windows: fix as proposed (`2346c0cec`).
- fix-code-consistency: no findings.
- fix-proposal: no findings.
- fix-proposal, unrated remark outside its lens, `summary.md` claimed code-under-test calls fall only if tests drive fewer verbs: fixed; the sentence now says fixture changes leave them as they are.

## Disputed

None.

## Deferred

None.

## Handed to the parent

F1, as the frontmatter states it.
The census behind its figures ran with `-parallel 1` and `-costkit.git-census`.

## Rulings

None.
