## Fixed

- `TestPayloadUse_MatchesDeclaredKeys/every_payload_command_has_a_row` (`internal/boardcli`):
  added rows for `goal`, `approve-goal` and `accept-check`, each checked against the keys its command declares.
  Committed as `f6ab88c67`; `lym gate test ./internal/boardcli` passed.

No new test function or file.

## Left: the gate still fails

`lym gate test --gate darn-write` passed tier1, but guard tier0 reports one failure the report does not list:

- `cmd/lym TestNoDeniedRecovery_ScannedSurfaceHasNone` (`cmd/lym/norecoverydeny_test.go:179`, `PATTERN-refusal-way-forward`):
  `contracts/specs/board-policy-goal-spec.md:20` offers the denied command "go test" (`` - run: `go test ./game/...` ``).

My edit did not cause it: the line comes with `ed556d643` ("board: a project states a goal with checks and a budget, which the operator approves").
The line is an example check inside the goal format, so the parent decides what it should show or whether the guard should allow it.
The next gate run will fail on this until it is changed.

The gate linted no comments; my edit adds none.
