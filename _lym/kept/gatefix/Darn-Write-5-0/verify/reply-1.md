Both listed failures are fixed in `internal/shuttleengine/claudeengine/accountverbs_test.go` and committed.
`lym gate test --gate darn-write` then reported no failures.

- `TestClaude_ShowAccounts/AnAccountThatAdmitsNoSessionIsTakenWhenNoOtherHoldsALogin`:
  the expected total was in the old score unit; it is now `-0.05`, the same room as a share of the 95% target.
- `TestClaude_SetAccount/AutoClearsThePinAndResolvesTheSettingUpTheHub`:
  account 1, at 95% of its week with the reset an hour away, now rightly ranks above an unread account.
  The row seeds account 2 with 10% weekly use, so account 2 has more headroom per hour.
  The asserted row is unchanged.

No failure was left.
