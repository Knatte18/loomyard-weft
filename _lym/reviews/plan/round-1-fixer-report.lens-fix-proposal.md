```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer proposals the fixer carried out as proposed (fix-proposal lens).

**MEDIUM: F5's proposal leaves no caller in this part that refuses a pairing of another handshake version**
- Changed text: card 8, "`DecodePairing` … refuses a missing or non-positive version … It returns any other version for its caller to act on; under D2 that caller is the server, which drains on another handshake version in farm-pair-bootstrap."
- Case: before the fix, `DecodePairing` refused unknown versions, so this part's server could never store or dial with a pairing it cannot speak. Now a pairing with `"version": 2` decodes. Card 11's `Run` then stores it as `<install dir>/<pairings>/<hub>.json` and dials its caller with handshake 1. No card in this part acts on the version.
- Evidence: card 11's Intent reads the pairing "through `farmwire.DecodePairing`, and stores it", and states no version check. Its `TestRun` rows have no row for a version other than `HandshakeVersion`. The drain the proposal relies on belongs to farm-pair-bootstrap, as the overview's "scope of this part" decision says.
- Needed: card 11 should state what `Run` does in this part with a decoded version other than `farmwire.HandshakeVersion`, for example refuse it naming the field and the way forward, and add a `TestRun` row for it.

The other as-proposed fixes held up:
- **F2 (new session):** `Setsid` works alongside the clone flags.
- **F3 (one-second floor):** card 13's reconnect waits at most the rest of one second, never a backoff.
- **F4 (command order):** matches D2, and card 16's "start exits naming the pid" line still holds.
- **F6 (scripted guards):** the scripted `ProcessCap` needs no writer, because `runTierCommands` prints the cap line itself (`internal/gatecli/tierrun.go:185`). The scripted `MemoryGuard` writing its own line matches the production guard (`memoryguard.go:287`).
- **F7 to F12, F14, F15:** no breaking case found.

Tool calls:
- grep of `internal/gatecli/processcap.go` and `tierrun.go`: checked whether the production process cap prints its own line, which decides whether card 5's scripted `ProcessCap` must also write to stderr. My context showed only the memory guard's print site.
