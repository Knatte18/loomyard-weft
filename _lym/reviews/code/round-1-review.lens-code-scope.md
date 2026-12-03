```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: tracing each change in the diff to the board entry's goal points, and each goal point to the changes that build it.

**Decisions.** The answer key is a decision record alone. It has no `Added after Discussion` entries. The goal points come from the `## Goal` board entry; the two Operator decision bullets say the same as W1 and W2.
- W1: admission checks only the five-hour window. The seven-day window stays out of admission and may still weigh in the order.
- W2: the five-hour target sits close to the limit, as its own setting.
- W3: check the burn measurement against the account's real usage, and fix it if it overcounts.
- W4: `docs/reference/claude-accounts.md` describes the new rule.

**Per change:**
- C1, rates at a key's own share: `rateTally.rate` removed, `rateOf` rewritten, and `forecast.go:95-113`. Also the `TestMeasureRates` rows and doc comment, the rate lines in `doc.go:121-123`, and the rate paragraph in `claude-accounts.md`. Traces to W3.
- C2, five-hour-only admission: `refusal` at `forecast.go:204-221`, the `forecast.go` file header and the `accountreserve.go` doc comment. Also the `TestAccountForecast_Refusal` doc and its rows: seven-day at 110 % admits, five-hour at the target admits, 96 % refuses. Traces to W1.
- C3, the new `claude.pacing.five_hour_target` with default 95: `PacingConfig.FiveHourTarget`, `pacingSettings.fiveHourTarget`, `pacingFiveHourTargetKey` and `resolvePacing` in `pacing.go`, the `template.yaml` `five_hour_target` line, and `TestLoadConfig`'s expected config. Traces to W2.
- C4, pick factors paced to the five-hour target: `weeklySpendScore` and `windowRoomScore` in `pickorder.go`, the `window_room` comments in `template.yaml`, `doc.go` and `claude-accounts.md`. Forced by C3, since the `target` field they read is gone. W1 keeps the seven-day window in the order.
- C5, `claude.pacing.target` retired: `retiredPacingTargetKey` in `pacing.go:28-29`, the `RetiredKeys` entry and doc comment in `config.go`, and the Settings line in `claude-accounts.md`. Forced by C3: without it, a machine file that still sets the old key would be refused at load.
- C6, test seeds moved past the new target, in the reservation (95/90 → 98/97), pick-order (95 → 97) and account-view tests (Overview total 90 → 110; ShowAccounts seven-day 100 → five-hour 100). Forced by C2 and C3.
- C7, the `horizon` comment in `template.yaml` drops "so the seven-day window refuses only…". Forced by C2, which made it stale.
- C8, `docs/overview.md` names the five-hour-only rule and the new key. Forced by C2 and C3.
- C9, commit 5328c9775 re-breaks the account pacing comments at sentence boundaries. It touches only comments this diff changed, so it is forced by C1 to C5.

**Per decision:**
- W1 is built by C2, with C4, C6, C7 and C8.
- W2 is built by C3, with C4, C5 and C6.
- W3 is built by C1.
- W4 is built by the `claude-accounts.md` hunks of C1, C2, C3, C4 and C5.

**Findings:** none. Every change traces to a goal point or is forced by a traced change, and every goal point has a change that builds it.

**Tool calls:** none. Every hunk and the decision record were already in the inherited context.

**Throwaway repositories:** none created.
