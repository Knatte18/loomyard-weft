```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code changed for F1–F3.

**LOW: `tools/retro/retro.sh`, the new `lym_dir=` line.** For an anchor whose directory name has a non-ASCII character, the script still reads nothing and reports nothing missing.
- **Input:** a tag holding `tjänst/_lym/usage/session-s1.json`.
- **Run:** `git ls-tree -r -d --name-only` prints `"tj\303\244nst/_lym"`, quoted. awk's `$NF` is then `_lym"`, which does not equal `_lym`, so `lym_dir` falls back to `_lym`.
- **Result:** usage, shed and review reads all come back empty. That is F1's symptom, and the header's "under the shallowest _lym directory of its tree" does not hold here. I reproduced the quoting in a throwaway repository.
- **Way to fix:** `git -c core.quotePath=false` on the `-d` listing. The two later `ls-tree --name-only` calls under `$lym_dir` need it too, or their quoted paths break `git show "$tag:…"`.

I found nothing else:
- **`repoPath` and `unmarkedAnchor`:** a hub anchored at `.` returns early. An absent directory gives no names and no error, `""` reads the root tree, and both read errors are returned.
- **`Log`:** prefix trimming still holds when the tip resolves to `.`.
- **`tokencount -weft`:** it passes `.`, so its behaviour is unchanged.
- **Retro test:** it was seen to fail with the root-only read restored.
- **F3:** comments only.

The new `unmarkedAnchor` branch has no test, as the review asked, so I don't count it as a finding.

Throwaway repository: `.scratch/gitcheck-fix-code-correctness`, created and removed.

Tool calls:
- `grep` for `dirTreeAtRevision` in `historyreads.go`: my context lacked its handling of `""` and absent directories; it is not in that file, so this returned nothing.
- `git init`, `hash-object`, `update-index`, `write-tree` and `ls-tree` in the throwaway repository: my context did not show how `ls-tree` prints a non-ASCII path.
- `rm -r` of the throwaway repository, with a `grep` for `dirTreeAtRevision` across `internal/gitrepo`: the function body in `blobread.go` was not in my context.
