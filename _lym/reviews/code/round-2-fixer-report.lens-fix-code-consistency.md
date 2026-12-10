```yaml
lens: fix-code-consistency
outcome: reported
```

I checked that the F1 and F2 fixes agree with the sibling docs and code comments, and reran each finding's own search across the repository.

Unchecked sets: none. I reran the searches for both F1 and F2.

**F1 search** (`every verb and flag`, `as tenter defines`, `as tenter has them`, `tenter's plain help`, `verbs and flags` in `.go` and `.md` files outside the run records): the only hit left is the rewritten `cmd/lym/tentermount.go:17`, which now reads "mounted with tenter's verbs and flags". No stale claim that every flag is tenter's remains.

**F2 search** (`lym tenter`, `tenter mount`, `initialis`, `LYM_LOG_FILE` in `docs/overview.md`, `pattern/` and `cmd/lym`): the initialiser statement exists only in `pattern/PATTERN-cli-cobra.md:85-86`, which is the one fix site the review named. No sibling claims the subtree runs free of lym's initialisers.

Findings:

- **LOW** — `docs/overview.md:1249-1250`, the `tenter` module bullet: "with tenter's verbs, its plain output lines and its exit statuses, 125 for a usage error". The fix left this unchanged. The pattern section and summary now say lym's root flags reach the subtree, and that `--json` exits 0 where standalone tenter refuses with 125. This bullet still presents the subtree as having tenter's own exit statuses and says nothing about the root flags. It is not false: 125 still holds for tenter's own usage errors. But it is a twin of the pattern section's first line, and that line had to change. The F1 fix sites never named it.
  Evidence: `docs/overview.md:1250`, set against `pattern/PATTERN-cli-cobra.md:82-84` and the review's statement that `lym tenter --json` "prints cobra's plain help with lym's Global Flags and exits 0".

The `cmd/lym/main.go:6-7` package doc ("runs as tenter's own binary runs it: the root's hook, the JSON error envelope and the exit sweep leave that subtree alone") matches the unchanged second line of the pattern section, which the review left in place. No finding there.

Throwaway repositories created: none.

Tool calls:
1. Grepped the repo for the F1 claim phrases, to rerun F1's search across files my context did not hold.
2. Grepped `docs/overview.md`, `pattern/` and `cmd/lym` for the mount and initialiser terms, to rerun F2's search over siblings my context did not hold.
3. Read `docs/overview.md:478-492` and `:1247-1252` and `cmd/lym/main.go:1-12`, the sibling passages call 2 found, which my context did not hold.
