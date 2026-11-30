```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, confirming that the F2–F4 changes cover every member of each finding's set.

Findings left unchecked: none (F2, F3 and F4 rerun; F1 is `decision`-class and the fixer did not fix it).

no findings

- F3: the only stencil sites for the message-part rule are `burler-step-fix.md:54-55` and `burler-review-format.md:46-47`, and they agree. The `_lym/landing/summary.md` twin was updated.
- F4: the one fixer-facing `git diff` order in the burler stencils (`burler-step-fix.md:67`) is now conditional. The other `git diff` hits address read-only lenses or reviewers.
- F2: the fixer's commit `7195d92cc` carries the `Root-Cause:` trailer, which names both defects.

Tool calls:
1. grep of `contracts`, `docs/overview.md`, `docs/specs` and `internal/burlerengine` for the message-part wording: my context lacked a search for twin sites.
2. grep of `contracts/stencils/burler/` for git and commit orders: my context lacked the other burler stencils.
3. `git log` of `bf67eead8..HEAD` with `Root-Cause` trailers: this reruns F2's search over the range's commits as it now stands.
