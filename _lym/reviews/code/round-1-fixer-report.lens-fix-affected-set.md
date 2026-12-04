```yaml
lens: fix-affected-set
outcome: reported
```

Task: the fix-affected-set lens on F1 (subgid keyed by uid), F2 (blast radius) and F3 (run user id doc).

**Finding 1 — LOW — `_lym/landing/summary.md:16`**
- **Changed text:** the F3 fix reworded the doc at `internal/testkit/lymbin/farm_linux.go:110`.
- **Problem:** the twin sentence in the change description still reads "with the highest mapped id as its uid and gid". That is the same overstatement F3 corrected, since the id is the highest one both maps hold.
- **Evidence:** I read this line when the fixer read the summary. My grep missed it only because `grep -r` doesn't follow the `_lym` link. Outside `_lym`, no `.go` or `.md` file carries the "highest mapped" wording.
- **Fix (not made):** edit that line of the summary, then re-run `lym loom validate-description`.

**F1 — no findings.** `readSubordinateRange` has one caller, at `farm_linux.go:201`, and it now passes `account.Uid` for both the subuid and the subgid file. No other `account.Gid` use feeds a subordinate-range lookup. The `account.Gid` hit in `internal/farmserve/launch_linux.go:55` is an unrelated gid parse.

**F2 — not checked** against the diff of `internal/farmserve` and `internal/lymdirs`. The single edit, to the `**Blast radius:**` value, is already in the summary.

**Tool calls:** 1. A grep for `readSubordinateRange`, "highest mapped", "highest id" and `account.Gid` across `.go` and `.md` files, to check the finding sets. My context held only the changed file.

No throwaway repositories created.
