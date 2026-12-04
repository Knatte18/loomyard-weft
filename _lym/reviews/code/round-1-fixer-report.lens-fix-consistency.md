```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1, F2 and F3 change set for sibling text that no longer agrees with it.

**LOW:** `_lym/landing/summary.md:16`, "with the highest mapped id as its uid and gid".
- This is the twin of the F3 doc fix. The code doc at `farm_linux.go:110` now says the run user gets "the highest id that both the uid and the gid map hold", because `runID = min(uids.size, gids.size)`.
- The change description still carries the overstated wording that F3 corrected. When the two ranges differ in size, "the highest mapped id" is wrong in the same way.
- A fix that matches the code would be "the highest id that both the uid and the gid map hold".
- If the fixer edits this line, `lym loom validate-description` must be run again afterwards.

Nothing else disagrees:
- **F1:** `readSubordinateRange`'s doc ("the user name or the id") and its `id` parameter agree with the call that now always passes `account.Uid`. A grep for `account.Gid` and `readSubordinateRange` finds no other caller or test.
- **F2:** `**Blast radius:** farm` is one word and `validate-description` passed.

Tool calls made:
1. `grep -rnE "highest mapped|account\.Gid|readSubordinateRange|Blast radius"` across the repo's `.go` and `.md` files. I ran it to find twins and callers of the changed text, which my context lacked beyond the two edited files. Throwaway repositories created: none.
