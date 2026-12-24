```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff of c391477ae. I traced it by reading and ran no PowerShell or batch.

**Functions and branches run**

`internal/peercli/join.go`
- `awaitsWindowsScript`
  - Correct: outside WSL, own tailscale, a recorded own-user mode and `--own-user` all return false.
  - Correct: a missing record and revision 3 return true, revision 4 returns false, a malformed record returns its error, and an empty distribution name returns the refusal.
- `runJoin`, awaiting
  - Correct with `--send`, `--farm-for all`, no flags, and `--farm-for none`. `found` is nil, so there is no pin, `releaseKeyText(nil)` says none is pinned, and `foundText` gives the cause.
  - Correct on a "no" answer or a confirm error: nothing is recorded.
- `namedFound` error while awaiting
  - Correct. With `found` nil, only the "neither linked nor found" case can occur. The two-answers case is unreachable, so no other refusal is swallowed.
- `runJoinNamingUnread`
  - Correct for `--farm-for septim` (farm script) and `--trust-orch septim` (feed script). An already recorded farm role still gets the farm script through `record.Farms()`.
- `planSSHJoin`, awaiting
  - Correct. After the far machine is added, `all` holds it alone, so the rewrapped error is again only the unlinked name. A far release key is still shown and pinned.
- `recordJoin`, `recordSSHJoin`
  - Correct. A failure after the record is written says that the join is recorded, and a rerun repairs it.
- `finishJoin`, awaiting
  - Correct. The Windows step is always lacking here, so `next` never reads "nothing else to do". `Start` keeps the mode empty on a new machine and picks the script from the recorded role.
  - Correct on a `readyMachine` failure: it is reported with the fields.
  - Correct when a service already runs in this state: it reads the role from the record live, so the missing restart loses no role.

`internal/peercli/start.go`
- `errUnnamedDistro`: correct, the text is unchanged.

`lymnet/peerengine/farmwindow.go`, `MissingFarmStep`
- Correct: no record, no `peers` directory, a broken record, not joined, joined with no farm role, Windows step lacking, peer step lacking, and an empty mode with a farm user.
- Wrong: WSL with an empty distribution name (finding 1).
- Wrong: a farm that is down for a cause outside the root steps (finding 2).

`cmd/lym/farmwatch.go` and `WatchLines`
- Correct: serving, a read error, a missing step, and a step error.
- The default line is wrong in the cases of findings 1 and 2.

`lymnet/peerengine/windowssetup.go`, memory line
- Correct: no file, key missing with half the host's memory below or above the target, `32GB` below, equal, above, `MB`, bytes, a trailing comment, an empty value, a commented-out line, and CRLF endings. An unmatched regex gives empty groups, so `.Trim()` is safe. The quoting holds under cmd and PowerShell.
- Wrong: `memory` in a section other than `[wsl2]` (finding 3).

`feedScriptEnding`
- Correct: joined, not joined (`peer start` refuses and names the join), and after a failed step ("Setup failed" is printed, then the start runs).

**Findings**

1. **LOW, design, `cmd/lym/farmwatch.go:41`.** In WSL with `WSL_DISTRO_NAME` unset, such as an sshd login, the view can say "No setup step is missing" while the Windows script has not run.
   - The raw environment value is passed, and `MissingFarmStep` reads an empty name as "outside WSL".
   - Case: joined with `--farm-for all`, script not run, no farm user. The mode is empty, so `LackingRootSteps` skips both steps and returns none.
   - The farm window itself is not affected, since `wsl.exe -d` sets the name.
   - Evidence: `lymnet/peerengine/start.go:180` and `:198`, `internal/peercli/start.go:39-51` (an sshd login has no name), `lymnet/farmserve/peerruns.go` default branch.

2. **LOW, design, `lymnet/farmserve/peerruns.go`, default branch of `WatchLines`.** The line "No setup step is missing: the peer service starts the farm" is false in two states.
   - After a release whose farm server failed to start, the keeper leaves the farm down until a newer release arrives or the record is lifted. `MissingFarmStep` does not read that record. The line's `lym peer start` does lift it, but only the first half of the sentence is wrong.
   - An own-user machine that lacks its subuid entries, `newuidmap` or user namespaces lacks a root step that `LackingRootSteps` never checks.
   - Evidence: `lymnet/farmserve/serverkeeper.go`, `decideServerStep`, `case facts.failed != 0: return stepLeave`; `docs/gate-farm.md`, "Serving peers as your own user".

3. **LOW, design, `lymnet/peerengine/windowssetup.go:164`.** A `memory` line outside `[wsl2]` counts as the operator's setting.
   - The regex is not bound to a section. WSL ignores such a line, so it runs on half the host's memory while the script keeps the line and sets no target.
   - Before the diff, a readable value below the target was removed and written under `[wsl2]`, so this case is a regression. It is rare.

4. **LOW, design, `internal/peercli/join.go:625`.** A peer service started between the awaiting join and the Windows script can keep telling peers that it serves in no mode.
   - `Discovery.FarmUser` is read once at process start. The script then creates the farm user, and its final `peer start` leaves a running service as it is.
   - Before the diff, the second join restarted the service.
   - It needs an operator's own `lym peer start` before the script. Runs do not depend on the mode, so the visible effect is `serves no peer` in the peer's view.
   - Evidence: `lymnet/farmserve/peerservice.go:379`, `internal/peercli/start.go:270-282`, `lymnet/peerservice/exchange.go:434`, `internal/viewcli/farm.go:45`.

**Tool calls**
- `lymnet/peerservice/exchange.go` excerpts and a search for `FarmUser` and mode uses: the context showed that the flag is set at start, not what it affects.
- `lymnet/internal/records` and `filelock`: the context did not show what `ReadRecord` does when the directory is missing.

I created no throwaway repository.
