```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun F1's search for places that still call tier2 pending, and check the fix covers them all.

Unchecked findings: none (F1 is the only finding).

no findings. In `docs/research`, `_lym/landing`, `_lym/loom`, `_lym/discussion` and `_lym/plan`, the search surfaced no other text about this change saying tier2 is unset or asking someone to run the set command. `_lym/landing/summary.md:11` now reads as set. The one other related hit, `_lym/loom/friction/burler-code-r1.md:3`, is a past round's friction note and outside F1's set.

Tool calls:
- One `grep` for pending-tier2 phrases over the directories above. My context held only the summary and the report, not the other places such a claim could sit.
