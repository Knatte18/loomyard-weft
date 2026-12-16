```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix to `_lym/landing/summary.md` agrees with its surroundings (lens fix-code-consistency).

Sets left unchecked: none.

no findings

- **F2 (the cap's margin):** the removed bullet was the only statement in the live summary that the 3 s cap has no measured margin. The Design decisions bullet and the `brokerKeepWarmCap` comment both still record the measurement. The only other occurrence is in the timestamped `_lym/landing/summary-20261216T142928Z.md`, which I read as an earlier snapshot rather than a second copy to update.
- **F1 (package timing):** the reworded line, "not timed on a quiet host after the last cut", does not conflict with the 61.6 s / 67.3 s before figures. The search of the summary and `internal/creelcli` turned up no claim that the package is now within 60 s.

Tool calls:
1. `grep` for `brokerKeepWarmCap` and margin wording across Go and Markdown files: my context held no repo-wide search.
2. `grep` for timing and budget wording in `_lym/landing` and `internal/creelcli`: my context held no search for other timing claims. The two `PATTERN` paths I passed do not exist at the repo root, so those were not read by this call; call 1 covered all Markdown files for the cap wording.
