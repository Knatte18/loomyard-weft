```yaml
lens: fix-proposal
outcome: reported
```

Task: check the reviewer's proposals that the fixer carried out as proposed.

**1. MEDIUM: `_lym/landing/summary.md`, "held each hub for under two hours" (F1)**
- F1's proposal removes the `sbone` duration and the "under two hours each" claim from the report, because the approval did not release `sbone`.
- The change description still says the refusal "came only at the first commit, after the writer's work, and held each hub for under two hours".
- The next lines of the same bullet say `sbone`'s commit was refused after the approval and its writer stayed uncommitted, so `sbone` was not held for under two hours.

**2. MEDIUM: report, finding "A stuck tented writer or gate fixer…", and the body of `tented-stuck-writer-no-revive` (F3)**
- The new text says the fixer "accounts for about 3 minutes before the hibernation at 20:34:20 and 2 after it, and the session shows that an expired login stopped it". The note says it "accounts for about 5 minutes of awake time".
- The session `e9a41a51` shows the fixer was not stuck in those minutes. It called `lym gate test --gate darn-write` at 20:31:11. The call returned after the wake, at 06:56:03, with "the run is still going after 3m26s (running tier0)". API requests followed until "Login expired" at 06:58:19.
- So the first 3 minutes were the fixer's gate running. The expired login came at the end of the last 2 minutes and held nothing before the 06:58 reading.
- The text still offers this time as evidence of a stuck fixer that a revive did not recover. The case for that rests only on the orch's account of a draft in the input box, which the session does not show as blocking anything.
- The report should say the fixer was running its gate, then ended on the expired login.

No findings on the F2, F4 or F5 proposals. For F4, the creel log confirms that the trial writer posted nothing about the tier choice before 06:58 the next day.

I created no throwaway repository.

Tool calls:
- `lym creel log --from ly:area-trial-sandboxes-round-3:darn --since 2026-12-16T20:18:00Z`: checked "the trial writer did neither"; my context held only mail 8799, not the writer's later mail.
