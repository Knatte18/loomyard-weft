```yaml
lens: fix-affected-set
outcome: reported
```

Fix-affected-set check of the plan change set: did the fix cover every member of each finding's set?

Findings left unchecked: none with a set premise. F4 and F12 are single sites, so there was no set to rerun.

Covered in full:
- **Broker verb listings (F9 and card 6):** the code lists, refusal texts, `doc.go`, the pattern background and overview lines 431, 432 and 1184 each have a card.
- **`gitexec` spawn sites (F5):** `--version` probe, config listing, `remote get-url` and `runAttempt`.
- **The shim's own git reads (F2):** alias, repo, is-commit, rev and hooks path.
- **Reset callers (F3):** the dependency plan has one, `webster-reset`, which passes no floor, so card 4's nil-`ReadFloor` statement holds.
- **Docs saying a tented process runs git itself:** covered by cards 2 and 8.
- **Also covered:** F1, F6/F13, F7, F8, F10 and F11.

Finding:
- **LOW, cards 9 and 10 with `docs/overview.md`:** F9's coverage adds the placeholder to the policy passage, but two nearby descriptions of the same changes stay incomplete.
  - The `internal/tenting/` tree line (428) lists what the package does and omits the shim directory and script writer (cards 1 and 9).
  - The tented-start passage (787-801) lists what lym creates before a start and omits the shim directory, and no card says the shim goes first on PATH there (card 10).
  - Neither sentence becomes false.

Tool calls (4 of 6; no throwaway repositories created):
1. Repo-wide grep for broker verb listings: my context held only the sites the review and fixer had opened.
2. Grep of `docs/overview.md`, other docs and code for statements about tented git and state directories: my context had only parts of the overview.
3. Grep of `internal/gitexec` for spawn sites: my context had no full list.
4. Grep of the dependency plan for `ResetMoving` callers: my context had only its card 7.
