```yaml
lens: fix-affected-set
outcome: reported
```

Findings, with an unchecked list at the end. Each search was one grep.

**MEDIUM — three `farmlisten` tests hardcode protocol 4 and will fail after the bump to 5.**
- Changed text: `const ProtocolVersion = 5` in `internal/farmwire/messages.go:6`.
- The tests expect the literal text of the refusal, which names the listener's own version:
  - `internal/farmlisten/state_test.go:34` expects "this lym protocol 4".
  - `internal/farmlisten/relay_test.go:43` expects "this listener protocol 4".
  - `internal/farmlisten/socket_test.go:95` expects "protocol 4".
- The refusal text is built from `farmwire.ProtocolVersion` (the same tests use the constant for the connected farm), so these literals now disagree with it.
- The fixer ran `lym gate test` only on `./internal/gatecli ./internal/farmwire`, so the failure was not seen.
- I did not run the tests or read the refusal-building code. The failure follows from the literals and the constant's use in these tests.
- This is a set the bump had to cover, and the review's F2 fix said "tests" read the constant. Update the three literals to 5, or build the expected text from the constant.

**Checked, no finding:**
- F1: `internal/gatecli/copies.go:151` is the only fold of `Failures` in non-test code. `GuardKills` is now folded at the same place and cloned at line 111.
- F4: `noVerdictResult` has the single caller at `internal/gatecli/farmattempt.go:358`, and the fix covers it.
- `GuardKills` writers and readers: all sites outside tests are `internal/gaterun/command.go:125`, `internal/farmserve/runner.go:229`, `internal/gatecli/tierrun.go:476`, `internal/gatecli/farmattempt.go:360` and `368`, and `internal/gatecli/copies.go`. None other builds a record without kills.

**Left unchecked:** other `ProtocolVersion` literals in non-Go files, such as docs or scripts. My search covered only `.go` and `.md` under `internal` and `docs`.

Tool calls:
1. One combined grep for the `Failures` fold, `noVerdictResult` callers, protocol-version literals and `GuardKills` sites. Context lacked a repository-wide search.
2. A grep of the three `farmlisten` tests, to confirm whether the literal "protocol 4" is derived from the constant.

No throwaway repositories created.
