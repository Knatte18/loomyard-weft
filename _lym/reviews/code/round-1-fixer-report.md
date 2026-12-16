---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The judge and fixer bullets are as proposed. In the implementer, designer, orchestrator and review-fix stencils I did not add `beside the PATTERN.md you read`: those agents get the overview inlined (their banners say so) and have read no PATTERN.md. Each bullet instead says where pattern/ lies: beside PATTERN.md in the working directory, or at the repository's root."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The new row writes the anchor record through fabricengine.RecordsWorktreePath, since importing internal/weftname from this package fails the fabric-vocabulary guard (internal/lymcwd/enforcement_test.go:943). Its stand-in is `sh` with a script `harden` at the anchor instead of `true`, so the row also pins the directory the clear verb runs in, which the proposal left unverified."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Code review round 1 — fixer report

## What changed

- F1: the six PATTERN directive stencils under `contracts/stencils/pattern/` name the repository's root as the fallback.
  The change description's design decision and its bullet on the stencils say the same.
- F2: the failed sandbox clear in `internal/pairteardown/teardown.go` names the pair's anchor,
  and the worktree root when the anchor cannot be read.
- F3: `TestClearWorktreeSandbox` gains `RootAtASubfolderAnchorIsCleared`.
  It failed with `cleared = false; want true` when the lookup used the worktree root,
  and with `cannot open harden` when the verb ran in the worktree root.
- F4, F5, F6: the doc comments in `websterengine/geometry.go`, `loomshed/plancontext.go` and `hardenshed/doc.go`.
  The F4 and F5 text is split into two sentences each, as the comment lint requires.
- F7: the change description's blast radius is `hub`.

The last gate calls passed over the changed packages with tiers 0 and 1 and the guards.
`lym loom validate-description` and `lym loom lint-comments` pass.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the description's test list omits the new row: fixed.
- fix-code-consistency, LOW, other refusals say to run the sandbox clear "in the task worktree": disputed.
- fix-proposal, LOW, the F3 row does not pin the directory the clear verb runs in: fixed, in a second F3 commit.

## Disputed

No review finding is disputed.
One self-check finding is:

- fix-code-consistency, the "in the task worktree" refusals (`internal/landingshed/finalize.go:349`,
  `internal/shedadapters/bouncer.go:1712`, `internal/hardenshed/reap.go:148`, `internal/hardenshed/round.go:23`).
  Ground: premise false.
  The phrase is the repository's usual name for where a task's verbs are run, not a path to the git root:
  `internal/landingshed/finalize_owner.go:22` and `internal/shedadapters/burlerfix.go:116` use it for `lym loom resume`.
  F2's text differs because it printed the root's path.

## Deferred with reason

None.

## Rulings

None.
