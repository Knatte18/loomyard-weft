---
round: 2
ledger:
  - key: empty-subsection-filter-merge-bypass
    rounds: [1]
    status: resolved
  - key: required-filter-silent-passthrough
    rounds: [1]
    status: resolved
  - key: include-origin-joined-to-cwd
    rounds: [1]
    status: resolved
  - key: closed-area-hook-unreachable
    rounds: [1, 2]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: sandbox-suite-f16-stale-chaining
    rounds: [1]
    status: resolved
  - key: rule-and-study-overclaim-overrides
    rounds: [1]
    status: resolved
  - key: emptied-process-disables-trusted-clean
    rounds: [1]
    status: resolved
  - key: valueless-trusted-entry-reemitted-false
    rounds: [1]
    status: resolved
  - key: shared-hook-rewritten-in-place
    rounds: [1]
    status: resolved
  - key: test-tag-unenforced-clause
    rounds: [1]
    status: resolved
  - key: summary-omits-hooks-that-stop
    rounds: [1]
    status: resolved
---
Round 1 opened eleven keys.
Round 2 resolves ten of them, each with evidence in the review, several checked against real git:
the empty-subsection guard in programKey, the required filter that now fails loudly instead of passing through, include origins joined to the worktree top, the rewritten sandbox suite F16, the corrected override wording in PATTERN, README and the study, the refusal of a repository filter process over a trusted clean or smudge, valueless entries re-emitted as `-c key`, the atomic same-directory write of the shared hook, the test-tag enforcement, and the change description's note on hooks that stop running.

One key stays open: `closed-area-hook-unreachable`.
The ruling chose option (a), accepting that the post-checkout hook neither installs nor runs inside a closed area, on condition that `internal/gitexec/doc.go` and the background of `pattern/PATTERN-gitrepo-client-boundary.md` say so.
Neither file says it yet.
Its class is now `consistency`, since the design choice has been made, and its fix is mechanical: the finding gives the exact sentences.
The loop converged at round 2.
