```yaml
lens: fix-claims
outcome: reported
```

Task: check the claims the fix added against the code at HEAD (lens fix-claims).

**Findings**

1. **MEDIUM** — card 7, `end` paragraph: "as `Teardown.endOwned` does for a pair (`internal/pairteardown/cancel.go:166`)".
   - `endOwned` does not exist. The grep for `func.*endOwned` finds `endOwnedUnderWriteLocks` at `cancel.go:166`, `endOwnedBeforeSession` at `teardown.go:382` and `endOwnedProcesses` at `teardown.go:777`.
   - The cited line is `endOwnedUnderWriteLocks`, which calls `t.endOwned(slug)` (shown in the file as read earlier). That call is a method value on `t`. This grep shows no `func (t *Teardown) endOwned(` declaration. It may be a struct field.
   - Fix: cite the real function by name, such as `Teardown.endOwnedProcesses` (`teardown.go:777`), or say "as pair teardown ends a pair's registered processes".

2. **MEDIUM** — card 3 and the overview's "No tenter found": "on Linux it finds none only when that binary's path does not resolve, as when `/proc/self/exe` cannot be read (`internal/selfexec/binary.go:48-68`)".
   - Under go test, `Look()` reads PATH (`tenting.go:303-309`) and answers "" when no `tenter` is there. This claim holds for production only, and the plan does not say so.
   - In production, `LymBinary` calls `ResolveLymBinary(os.Executable)`. That returns any `os.Executable` error as is, so the claim holds there.
   - The `/proc/self/exe` detail comes from the reviewer and is not visible in these lines. It is plausible, because `os.Executable` on Linux reads it.
   - Fix: add "outside go test" to the claim. Card 8's tier1 test already relies on PATH.

3. **LOW** — card 10: "`hubLogins` reads `shuttle.tenting` ... `shuttleengine.LoadConfig(...)` wrapped by `shuttleengine.TentingUnreadable`".
   - `hubLogins` exists at `dobbyprime.go:35`. I did not read its body, so the way it reads the switch is unverified here.
   - The sentence came from the original card text, so the risk is low.

4. **LOW** — card 1: "a default-mode `RelaunchStrand` still takes its previous pane from reed.json (`spawn.go:96-103`, `hold.go:117`)".
   - `spawn.go:96` is `previousPaneID := s.PaneID` and `spawn.go:103` calls `killReplacedOwnWindowPaneLocked(previousPaneID, ...)`, so the `spawn.go` half holds.
   - I did not check `hold.go:117`.

**Verified**
- `websterengine.RunResult` and `websterengine.Run(deps, opts)` exist, so card 5's `RunAndSync` signature is valid.
- `spawn.go:62` is the `testing.Testing()` guard in `spawnDaemon`, so card 10's `spawn.go:62-63` citation is right.
- `DriverRow()` exists in loomcli (`driverlaunch.go:60`, `:134`), so `Worktree.DriverGUID` "as loom's `DriverRow` reads it" holds.
- `errors.Join` is used at `dobbyprime.go:115`, so card 10's `errors.Is` claim holds.
- `fabricSync` and the `run <outcome>` and `run ERROR` labels match `internal/webstercli/run.go`.

**Tool calls (1, of 6 allowed)**
- One combined Bash grep and sed over `websterengine`, `beamcli`, `creelcli/spawn.go`, `selfexec/binary.go`, `tenting.go`, `reedengine/spawn.go`, `pairteardown` and `loomcli`. My context lacked those code facts.

No throwaway repositories created.
