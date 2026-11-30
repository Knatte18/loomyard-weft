```yaml
lens: guard-reach
outcome: reported
```

Restated task: this is the guard-reach lens. For each guard, refusal, branch or test row the cards add, I checked whether a real entry point can reach it, and whether the guarded state comes back on a path no card guards.

**Per guard, reachable or not**

- **Card 3**
  - The `decodeConfig` refusal of a malformed `farm.listen` (no port, port 70000, `http`, port 0) is reachable. `TestLoadConfig` reaches it through its machine-file sub-table.
  - Its way forward `--unset` exists: `internal/configcli/doc.go:59`.
- **Card 5**
  - Reachable through the existing tests that call `runTier`:
    - the `ScopeStartRefusal` and `TierMemoryCapRefusal` refusals (`tierrun_memorycap_linux_test.go`);
    - the "could not start the shell" refusal (`strayfiles_integration_test.go:141`);
    - the process cap's guard of a marker plus a positive sample period (`TestRunTierProcessCap`).
  - The `TestRunTierMemoryGuard` stderr assertion is reachable only conditionally (F1).
  - The rescripted guard seam's kills are not reachable from `gatecli` as written (F2).
- **Card 6**
  - `StrayLine` returning "" for a root git cannot list is reachable (its own row).
  - The fold of the stray check into `runTierChecked` behind `listed`, and the refusal check, is reachable through `strayfiles_integration_test`.
- **Card 7**
  - The nil-executor branch to `localExecutor` is reachable from every existing tier test.
  - The hand-built execution rows are reachable. `runWithSlots` with a nil pool takes no slot. `report` → `writeRecord` writes into `runLogDir`. `addFailedRuns` → `tierFailedRun` (`failurereport.go:77-89`) dereferences nothing nil.
  - `retryTier` does not rerun for an exit-1 result with an empty log.
  - Every attempt path reaches the seam: `runListed`'s empty scope, `runGreenAware`'s retry, and copies through `runTierChecked` → `runTierCopies`.
- **Card 8**: each `DecodePairing` refusal is reachable through its row.
- **Card 9**: reachable through their `net.Pipe` rows:
  - `ErrProof` for a wrong token on either end and for reflection;
  - the handshake silence timeout;
  - `Send` over the cap, and `Receive` of a header over the cap;
  - `ErrBadMAC` on a flipped byte, and the replay or out-of-sequence frame;
  - heartbeat and silence;
  - `Mux` handing an unregistered run id to `control`.
- **Card 10**: the test-binary refusal is reachable. It is `ResolveLymBinary`'s, which its own tests cover.
- **Card 11**
  - Reachable through `TestRun` rows: `ErrRunning` with a held lock and a pid file, the malformed pairing, the backoff steps, and the failed proof counted as a failed pass.
  - A lock held while the pid file is missing has no stated message and no row (F5).
- **Card 12**
  - Exit 2 for an unknown mode is reachable.
  - Exit 3 for `ErrRunning` is reachable, but the `/dev/tty` key wait in front of it hangs the tier1 row that drives it (F3).
- **Card 13**
  - Reachable:
    - the held listener lock (`ErrRunning`);
    - the bind failure with its cause naming pair;
    - closing a failed proof;
    - replacing an earlier connection from the same machine.
  - The replacement's state comes back as a tight loop no card guards (F4).
- **Card 14**: `installPrograms` stopping at the first failed build is reachable through its fake-build row.
- **Card 15**: each listen refusal is reachable through the first rows of `TestFarmListenAuthenticatesTheFarm`: outside a hub, `enabled` false, `listen` empty, and the token missing. The bind-failure cause is reachable through the held-port row.
- **Card 16**
  - The `enabled`-false refusal is reachable.
  - The missing-`lymfarm` refusal is not reachable from its row as written (F6).
  - `pickListenAddress`'s branches (held, bindable, picking a new port) are reachable through their tier0 rows. The third-pair `EndRole` branch is reachable through `TestFarmPair`.
  - The held branch depends on an address comparison no card fixes (F7).
  - Pair has no stated outcome outside a hub (F8).

**Findings**

- **F1 — MEDIUM, consistency, `internal/gatecli#TestRunTierMemoryGuard` (card 5).**
  - The row asserts the kill line in stderr, but that state only occurs when the production guard prints it.
  - `killTree` writes the line to `g.out` (`memoryguard.go:287`). `runTierCommands` never prints guard lines (`tierrun.go:188`).
  - Card 5's scripted `MemoryGuard func(ctx, pid) []GuardKill` "returns its kills" and is handed no writer. So the stderr assertion is reachable only if the scripted seam prints the line itself, which the card does not say.
  - The row also builds `wantLine` with `memoryGuardLine`, and the closure uses `testRunFlagPrefix` and `guardTree`. These move unexported into `gaterun`, or are no longer needed once the seam returns kills (`tierrun_test.go:452`, `:467-494`).
- **F2 — MEDIUM, consistency, `internal/gaterun#GuardKill` (card 5).**
  - The card says only "`GuardKill` is `guardKill` exported".
  - The existing type's fields `line` and `slicePressure` are unexported (`memoryguard.go:107-112`). A scripted seam in `gatecli` therefore cannot build a kill with its line or its slice-pressure mark.
  - That leaves `TestRunTierMemoryGuard`'s slice-pressure rows, "ASlicePressureKillMarksTheRunForARerun" and the two "…Judged" rows, unable to put the guarded state into the run.
  - Fix: state exported fields `Line` and `SlicePressure`, as card 5 does for `Stops`.
- **F3 — BLOCKING, design, `cmd/lymfarm/main.go` (card 12) and the `TestServerDialsTheNextCandidateAndFollowsAMovedListener` exit row (card 13).**
  - On `ErrRunning`, the program waits for a key whenever `/dev/tty` opens.
  - Neither the gate's tied child nor `farmkit.Start` starts a new session. `proc/tied_linux.go:19` sets only `Setpgid`, and card 12 says nothing of `Setsid`.
  - A gate run from an agent's tmux pane keeps the pane's controlling terminal. There the second `lymfarm serve` opens `/dev/tty` and blocks. Its read from a background process group gets SIGTTIN and the process stops.
  - Either way, the row "exits 3 with stderr naming the first server's pid" hangs instead of reaching its exit.
- **F4 — MEDIUM, design, `internal/farmlisten#Run` replacement rule (card 13) with the Shared Decision "a lost connection redials at once" (cards 11 and 13).**
  - Two farms that report one machine name each replace the other's connection.
  - Each loser redials at once, and its handshake resets the backoff to 1 s (card 11). So the replacement state recurs with no wait: an unbounded reconnect loop under the one-second floor of `PATTERN-daemon-wakeups`.
  - No card guards it. The focus names "two farms with one machine name" (`pattern/PATTERN-daemon-wakeups.md` "The rule", one-second floor).
- **F5 — LOW, consistency, `internal/farmserve#Run` (card 11).**
  - `ErrRunning` is "wrapped with the pid that file names", but the holder writes the pid file only after taking the lock.
  - A start that lands in that window, or finds an unreadable pid file, meets a lock held with no pid. No rule and no row say what that message names.
- **F6 — LOW, consistency, `internal/gatecli#TestFarmPair` (card 16).**
  - The row "a `lym` with no `lymfarm` beside it refuses naming `go run ./tools/deploy`" does not set `gate.farm.enabled`.
  - `runFarmPair` refuses on `enabled` false first, so as written that row meets the earlier refusal.
  - Also, `ensureFarmToken` runs before `keepFarmServer`, so the refused pair has already written a token.
- **F7 — LOW, design, `internal/gatecli#pickListenAddress` (card 16) with `internal/farmlisten#State` (card 13).**
  - `held` is decided by comparing the state's address with the written key, but no card fixes the form the listener records.
  - If the listener records the bound listener's own address form, the comparison fails. The address of the configured key or `Options.Addr` would keep it equal.
  - A failed comparison sends pair down the bind branch against its own live listener. That picks a new port and ends the listener, which breaks the row "a second pair keeps the address and the listener's pid".
- **F8 — LOW, consistency, `internal/gatecli#runFarmPair` (card 16).** The card resolves the hub but names no outcome and no row for a pair run outside every hub. Card 15 gives `listen` both.

**Tool calls**

- `grep` in `internal/configcli` and `internal/gatecli/failurereport.go`: confirmed that the `--unset` way forward card 3 names exists, and read `tierFailedRun` for card 7's nil-safety. Neither was in the manifest.
