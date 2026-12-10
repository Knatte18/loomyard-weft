## Goal

```markdown
## Why

The study `docs/research/llm-code-run-unconfined.md` (path 9):
every git call lym makes runs outside every tent, and honours hooks and program-running config in the repository.
A hook or config key an agent writes then runs at lym's next commit, merge, checkout, push or `gc`.

## What to build

In `gitexec`, on every call:

- `-c core.hooksPath=<a lym-owned directory outside every worktree and grant>`,
  holding lym's own post-checkout hook and nothing else;
  drop the chaining of a found hook as `post-checkout.user`;
- `-c core.fsmonitor=false`;
- no external diff and no textconv on any diff;
- no filter or merge driver named by `.gitattributes`, and no `include.path`, `core.sshCommand`,
  `credential.helper` or `gpg.program` taken from the repository's own config,
  as far as git's `-c` and environment let lym override them.

Keep what lym itself needs from git config working: the records store, Bolt pushes and the farm tree stream.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - closed-area-hook-unreachable (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-ddfcbd -->
- Ruled by arbiter on 2026-12-10, on finding F4, at round 1 at Code-Bouncer of run gitexec-hardening: Option (a). The board entry puts lym's hooks directory outside every worktree and grant, so add no area grant on it. Accept that lym's post-checkout drift warning neither installs nor runs inside a closed area. The fixer states this in internal/gitexec/doc.go, next to the hooks-directory paragraph, and in the background of pattern/PATTERN-gitrepo-client-boundary.md. The non-fatal install warning that runHookInstall logs inside an area stays as it is.
<!-- /lym:ruling arbiter-r1-ddfcbd -->

<!-- lym:ruling parent-3bbfc9 -->
- Ruled by parent on 2026-12-10, on finding F4: Choice (a): accept that lym's post-checkout hook does not run inside a closed area, and say so in internal/gitexec/doc.go and the PATTERN background. No new area grant: lym area is being replaced by tenter, and a grant there widens the run.
<!-- /lym:ruling parent-3bbfc9 -->
