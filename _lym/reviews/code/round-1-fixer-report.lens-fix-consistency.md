```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the round-1 fix change set.

- **MEDIUM**, `internal/fabricengine/doc.go`, `# Locks`, teardown-lock bullet: "Work that tears down, rebuilds, archives, hands over or takes over the pair takes it exclusive" leaves out the add that makes a pair, which also takes the lock exclusive.
  - Evidence: `runAdd` calls `t.lockPairTeardown(rec, l, slug, false, "re-run the command that made the pair")` (`internal/fabricengine/add.go:180`).
  - The base doc named `Add` among the takers (review F5).
  - `pattern/PATTERN-pair-remote.md` says "shared for a pair push outside a removal and else exclusive".
  - The fix is to add "makes" to the list, or to word it as "any other work on the pair as a whole".

I found no other disagreement between the changed `doc.go` text, the F6 comment in `destroy.go`, the two allowlist removals, `_lym/landing/summary.md` and the sibling text I checked.

Tool calls:
1. Grep of `pattern/`, `PATTERN.md` and `docs/overview.md` for teardown-lock, destructive-file, `gitrepo.New`, executor-loop and bookkeeping claims, because my context did not hold those sibling texts.
2. Read `add.go:165-200` and `PATTERN-pair-remote.md:50-60`, because my context held only the grep line for Add's lock call and a truncated view of the pattern rule.

I created no throwaway repositories.
