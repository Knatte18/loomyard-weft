```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the round-2 change set, which is the `_lym/landing/summary.md` edits for F1.

Sets left unchecked: none.

**Findings**

LOW: `_lym/landing/summary.md`, "Design decisions", "The entry then does not start until a machine that has the hub records the awaited entry as done."

The condition is true, but it reads as if any machine with the hub will eventually record it. A dobby refreshes only the refs that open entries it drives wait on (`driverWaiters`, passed as `waitsOn` in `battencli/foreignwaits.go`). `seedForeignWaits` skips a ref that is already recorded or already held by an open entry. So a machine that has the hub, but whose dobby drives no entry waiting on that ref, never records it done, and the wait can last indefinitely.

The rest agrees:
- The `.lym`-cache and `board.json` wording matches `boardengine/doc.go`, `PATTERN-lym-files.md` and the `ForeignWaitsFile` comments.
- My search found no mention of `foreign-wait-origin-read` outside `_lym`, which it excluded.
- All the text edits F1 asked for are present: both design decisions, the `.lym` cache line and the `legacybeam.go` split. The origin read is left unbuilt per the ruling.

**Tool calls**
- grep across the repo for stale cache and origin-read claims: my context held no repo-wide search for them.
- Read of `summary.md`: my context showed only the edits against the old text, and I wanted the edited whole in one view. It was largely redundant.
- grep of the `boardengine` and `dobbyengine` `doc.go` files: neither was in my context.

I created no throwaway repositories.
