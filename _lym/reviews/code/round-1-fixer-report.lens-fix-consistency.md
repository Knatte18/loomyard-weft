```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fixer's change set (twins and cross-references).

1. **LOW**. Changed text: `docs/research/platform/landlock-trials-2026-12.md`, design table, the `detach-client -E` row's last cell, "yes; the `-E` command runs restricted, its domain unmeasured".
   The row's assumption cell still reads "`detach-client -E` runs under its restriction (D6)", meaning the attach client's restriction.
   The cell opens with "yes" for the whole row and then says that half is unmeasured.
   The same change set rewrote the section 3 text to "which of the two domains it runs in is not measured" and added it to the open questions.
   A cell that limits the "yes" to the socket grant would agree with both, for example "grant: yes; the `-E` command runs restricted, whose restriction is unmeasured".

2. **LOW**. Changed text: the same report, section 7, "ABI 11 refuses filesystem bits 17 to 23 and 63, and scope bits 2 to 5, the bits the trial tried."
   The twin in `docs/research/platform/landlock-trials/failure-modes/main.go:7` still says "It also lists which rights and scopes beyond ABI 9 the kernel knows."
   That claims the whole range, which F7 narrowed in the report, while the program tries only those bits.
   Changing the comment does not alter what the recorded runs executed. The summary's note that the runs keep the code they ran is the argument for leaving it.

I found no other stale twin. The open-question lists in the report and summary agree, and so do the "bar pids, thread counts, ..." lists and the two "no lym production code" wordings. The README index link and the `run.sh` header also agree with the changes.

Tool calls (1 of 6): one `grep` over `docs/research` and `_lym/landing/summary.md` for stale copies of the changed phrases, because my context did not show the other trial programs' headers or other documents. I created no throwaway repository.
