```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced everything the diff's changes force outside the lines it touches.

**Per change, the set found and whether it is covered**

1. **`startOwnUserServer` now also needs an approved peer with an accepted hub** (`internal/machinecli/farmserver.go:35-36`).
   - Caller `internal/machinecli/start.go:228`: covered. Its exit code is unchanged and the `FarmServer` field comment was updated (`start.go:142`).
   - Package doc `internal/machinecli/doc.go:60-62`: covered.
   - Help text `internal/machinecli/cli.go` Long: covered.
   - Tests: `internal/machinecli/start_test.go` is covered (rows updated, row added, no assertion loosened). A grep of the other `_test.go` files that name `FarmServer` or `farm_server` (farmlive, gatecli, peercli) found none that drive `lym machine start`, so nothing else asserts the old behaviour.
   - `docs/gate-farm.md:414` (and `:413`): **not covered**. It still says the start brings up the farm server whenever own-user serving is on.
   - `docs/gate-farm.md:436` (runner setup step 5): still true, since step 2 approves a sender with `--hubs` first.
   - `docs/gate-farm.md:463`: still true.
   - `docs/overview.md:424`: a general description, still true.
   - `internal/peercli/start.go:257-259`: **partly stale**. The message for an outside-unit server says the unit takes over "at the next boot or the next `lym machine start`", but a machine with no accepted hub no longer starts it.
   - Ways forward in `lymnet/farmserve` that say to run `lym machine start` (`serve.go:258,478`, `scheduler.go:483`, `provision.go:328,347`, `rootrules.go:88`, `ownuser*.go`, `identity.go:142`, `ownrelease.go:55`, `peerruns.go:214`): all fire on a machine that already serves a peer, which has an accepted hub, so they stay true.
   - `lymnet/farmserve/modes.go:139` and `lymnet/farmlisten/state.go:157`: still true.
2. **Long help shortened** (commit `9015664a`, `cli.go`):
   - No test asserts the dropped wording. `cmd/lym/clitree_test.go:169` (`maxLongBytes`) is the cap the commit meets.
   - The commit has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and needs none. Commit `9ed36689` carries a `Root-Cause:` trailer naming the decision defect the diff removes, so it is covered.
3. **Test helper `serveOwnUser` now takes origins** (`start_test.go:844`):
   - Every call site in the file was updated: covered.
   - It uses `farmkit.WriteSenderRecord` (`lymnet/testkit/farmkit/peers.go:30`), which writes the record through the record's own approval verbs. That is no stand-in under PATTERN-test-stand-ins, and the new case is a row, as PATTERN-test-speed asks.
4. **PATTERN**: none is declared, and the diff edits no `PATTERN.md` or `pattern/` file. `machinecli` reaches `peerengine` only through its exported `Record`/`Peer`/`Hubs`, which fits PATTERN-network-module. Covered.

**Findings**

- **LOW · consistency** · `docs/gate-farm.md:414` (also `:413`)
  - The doc still says `lym machine start` starts the farm server through its unit whenever own-user serving is on. It does not say the start now also needs an approved peer with an accepted hub, so the diff leaves this doc stale.
  - Evidence: `docs/gate-farm.md:413-414` against `internal/machinecli/farmserver.go:35-36`.
  - Fix: add the accepted-hub condition to that sentence.
- **NIT · consistency** · `internal/peercli/start.go:257-259`
  - The outside-unit message promises the unit takes over "at the next boot or the next `lym machine start`". On an own-user machine with no accepted hub, `lym machine start` no longer starts the unit, so the second half no longer holds there.
  - Evidence: `internal/peercli/start.go:259` against `internal/machinecli/farmserver.go:36`.

No throwaway repository was created.

Tool calls:
1. A grep across `lymnet`, `pattern/`, `PATTERN.md` and `internal` for prose naming `lym machine start` beside the farm server, plus a list of tests naming `farm_server`/`FarmServer`. My context held only the docs and machinecli hits.
2. A grep of those test files for `lym machine start` or `machinecli` use, to check whether any test asserts the start's farm-server behaviour. My context held only their file names.
