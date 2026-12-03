```yaml
lens: fix-consistency
outcome: reported
```

Task: consistency check of the review-fix change set (fix-consistency lens).

no findings

Checked for twins left unchanged: pasted-command, keypress and `PasswordAuthentication` wording; the no-RAM-root way forward; the start lock, start log and farm-starter role comments; the farm section of `docs/overview.md`; and tests that run `gate farm start` against the operator's ssh config (the search found none).

Tool calls (2):
- Grep for the old wording across the farm packages and docs, plus the start-lock and starter-role comments and the overview's farm section: `lymdirs`, `runproc` and `docs/overview.md` were not in context.
- Grep of the `gatecli` tests for runs of the `farm start` verb: only some test files were in context.

No throwaway repositories created.
