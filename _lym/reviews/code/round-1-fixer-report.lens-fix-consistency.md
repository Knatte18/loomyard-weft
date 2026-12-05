```yaml
lens: fix-consistency
outcome: reported
```

Findings (fix-consistency):

1. **LOW** — `docs/research/platform/account-dir-trial-2026-12.md:361` and `:366`, in `## What the design leaves open`.
   - Summary: the F1 edit to the worktree item added the sentence "Leaving out `project` and `local` too would need lym to carry what it renders there, and was not tried." The original copy of that sentence was left in place.
   - Evidence: the grep returns it at both lines. The first sits inside the worktree item, and the second now trails the new MEMORY.md and `projects/` items, where it reads as if it belonged to them.
   - Change: delete line 366.

2. **LOW** — `docs/research/platform/account-dir-trials/run.sh` header, line 10 (the `session` description).
   - Summary: the header says `session` "writes its report to data/session-<layout>.txt and the digest of its trace to data/session-<layout>-digest.tsv".
   - Evidence: F8 now makes `runLauncher` return before `writeDigest` when `run.end` starts with `killed`, so a killed run writes the report and no digest. The header does not say this.
   - Change: add "a killed session writes no digest" to the header, or leave it as it is since the effect is small.

I found no other disagreement. In the report, the session numbering in the F9 text matches the Runs table. The new section 5 rows agree with the leaves-open items. The D10 plugin bullet agrees with the new user-setup bullet. `summary.md` agrees with the report brief.

Calls made:
1. `grep -n "Leaving out"` on the report file: to check whether the original sentence survived the F1 edit, which my context could not show.

No throwaway repositories created.
