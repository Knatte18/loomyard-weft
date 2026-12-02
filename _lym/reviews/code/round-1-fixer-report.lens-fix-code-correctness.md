```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix for correctness. I found three farmlisten tests that hardcode protocol 4 and will fail after the bump to 5.

**Findings**

1. **MEDIUM**: `ProtocolVersion` bumped to 5 in `internal/farmwire/messages.go`, but literals of 4 are left in three farmlisten tests.
   - `internal/farmlisten/socket_test.go:94` requires the refusal to contain "protocol 4".
   - `internal/farmlisten/state_test.go:34` expects "this lym protocol 4".
   - `internal/farmlisten/relay_test.go:43` expects "this listener protocol 4".
   - The refusal text is built from the constant, so each of these tests now fails. The fixer ran the gate only on `./internal/gatecli` and `./internal/farmwire`, so it missed them.
   - The fix is to change those literals to "protocol 5". The expected values must stay literals, not read from the constant. The `socket_test.go:96` message needs the same change.
   - I did not check whether other packages also pin 4 in other ways, such as a golden or a fixture. My grep covered `.go`, `.json` and `.md` under `internal` and `cmd`.

2. **LOW**: In `runFarmAttempt`, the no-verdict branch (`finished` and low free space) now records the kills but does not print each `kill.Line` to stderr. The verdict branch does print it.
   - The record is correct and the review did not ask for the print.
   - A caller watching stderr sees no kill line for a low-space run.

**Checked, no findings**
- **F1:** `mergeCopies` clones `GuardKills` (a nil clone stays nil) and appends copies 2..N in order. Copy 1's slice is no longer shared.
- **F4:**
  - `result` is only read when `finished` is true.
  - A `Refusal` result carries no kills.
  - The appended `gateslot.GuardKill` fields match the verdict branch.
  - `noVerdictResult` returns a record with nil `GuardKills`, so the append starts clean.
- **F3 and the summary:** the description validates.

**Tool calls**
1. Ran grep for a literal protocol 4 in `.go`, `.json` and `.md` under `internal` and `cmd`. My context had no check of tests that pin the number.
2. Read the lines around the three hits (`sed` over the three test files). My context lacked their content, and it showed that the literals are hardcoded.

I created no throwaway repositories.
