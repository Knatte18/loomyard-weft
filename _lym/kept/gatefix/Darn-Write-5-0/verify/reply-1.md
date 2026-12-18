# Gate fixer reply

## Fixed

- PATTERN.md headroom: 15833 → 15545 bytes, under the 15564 line. Commit `8e72ea30e`.
  Cut detail from the entries `PATTERN-code-conventions`, `PATTERN-run-fsm`, `PATTERN-hub-events` and `PATTERN-fabric-core`;
  each background file keeps it in its sections, and its opening paragraph matches the shortened entry.
  The entries the task declares (`PATTERN-autonomy-module`, `PATTERN-run-relay`) are unchanged.

## Left: not in the report, not caused by this fix

`lym gate test --gate darn-write` (tier1, farm machine septim) reports two failures in `internal/relayengine`.
The fix commit touches only `PATTERN.md` and `pattern/`, and I did not investigate them.

- `TestRelay_TakesOverTheOldModulesRecordAndMailbox` (`relayer_test.go:732`):
  `PostWith(question) = creel: unknown receiver "ly:AUTONOMY"; the names that exist: ly:orch, ly:p:implementer; want nil`
- `TestRelay_MailsTheOrchNothingForAnAgentWaitingOnItsAnswer` (`relayer_quiet_test.go:25`):
  `PostWith(ly:p:implementer -> ly:RELAY) = creel: unknown receiver "ly:RELAY"; the names that exist: ly:orch, ly:p:implementer; want nil`

The same run's vet and guard parts passed, and `lym loom lint-comments --base 63427a5e6` passed.
