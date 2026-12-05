```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fix carried out (F1's test rows and F2's rewording).

no findings

- **F1:** the "at sending" turn end carries `At = CompactSendingAt`, so it catches both dropping the comparison and loosening it to `>=`. In the unconfirmed row that time may be zero, which makes the step inert there but not wrong, and the other rows still cover the guard. The timed-turn-end row completes only because the boundary search runs first. The parent's two red-checks showed each break failing the test.
- **F2:** "no turn end may follow the abort" holds on both abort paths, since the turn-end abort has already consumed its turn end and the timeout abort guarantees none. The behaviour is unchanged. I found no sibling that the rewording contradicts.

Tool calls: none.
