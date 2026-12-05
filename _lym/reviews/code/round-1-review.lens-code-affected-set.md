```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced every reader, caller, doc and test of each changed behaviour.

**Per change, the affected set and whether it is covered:**

- **`runBuild` sets `buildDone` only after its shell starts** (`internal/gatecli/build.go:64`):
  - Callers: `runGreenAware` (`run.go:652`), `rerunOnLocalSlots` (`farmroute.go:454`) and `rerunAfterFarm` (`farmroute.go:602`). All three already check `!e.buildDone` before calling it and treat a refusal as `!ok`, so nothing else needs to change.
  - Field doc `run.go:532`: updated.
  - Package doc `gatecli/doc.go:282-283`: updated.
  - `runBuild` tests (`tierrun_test.go:284`, `tierrun_spawn_test.go:329`, `tierrun_memorycap_linux_test.go:222`) do not read `buildDone`.
  - Covered.
- **`answerHandoff` drains only for more slots** (`internal/farmserve/handoff.go:183`):
  - Updated: `handOff` doc and notice, file header, `farmserve/doc.go:32`, `farmwire/messages.go:95`, `cmd/lymfarm/main.go`, `farmdoc.go`, `docs/gate-farm.md`, and the integration test rows.
  - **Not updated:** `internal/farmwire/doc.go:114` and `internal/farmserve/serve.go:316` (findings 1 and 2).
  - Reviewed and left as is: `internal/farmserve/scheduler.go:79`, `drainRefusal`. It says "a farm server of another handshake version or slot count starts". A server with more slots does have another count, so it is still true.
- **`offersSlots` accepts a count of at least `slots`** (`internal/gatecli/farmssh.go:327`):
  - Its one caller is `startFarmOverSSH:273`.
  - The background start path, `farmStartDue:416`, reads only whether a farm is connected, so it agrees.
  - Updated: `TestOffersSlots`, the `startFarmOverSSH` doc, the `farmStartCmd` help and `docs/gate-farm.md`.
  - Covered.
- **The meaning of `gate.farm.slots` in practice:** a hub's count no longer replaces a larger count the running server offers.
  - **Not updated:** `docs/overview.md:1097` and `internal/gateslot/keynames.go:38` (finding 3).
  - Still accurate: `gateslot/doc.go:135` ("the run slots a start of the farm's server tells it to offer").
- **The `pair` output** gains a printed line and a `farm_slots` key (`internal/gatecli/pair.go`):
  - A grep of the `gatecli` tests finds no test that reads `runFarmPair`'s output or its keys.
  - `farmroute.go:262` has its own `farm_slots` log field, which is unrelated.
  - The `pair` help (`pair.go:88`) is updated.
  - Covered.
- **Commit trailers:** both commits carry a `Root-Cause:` trailer.
  - Each names the defect its diff removes: the early `buildDone` mark, and the exact-match drain together with the exact-match `offersSlots`.
  - Neither commit carries a `Pattern-Departure:` or `Loosened-Check:` trailer.
  - The directive declares no PATTERN changes.
  - `pattern/PATTERN-gate-farm.md` does not describe the slot drain rule.
  - Covered.

**Findings:**

1. **LOW, consistency** — `internal/farmwire/doc.go:114`
   - The package doc still says the running server "drains for a server of another handshake version or slot count".
   - It now drains only for more slots, and a handoff naming fewer slots joins it.
   - Evidence: `internal/farmwire/doc.go:114` against `internal/farmserve/handoff.go:183`.
   - Fix: say "of another handshake version or of more slots".
2. **LOW, consistency** — `internal/farmserve/serve.go:316`
   - The doc of the `draining` field says the server drains "for a server of another handshake version or slot count".
   - This is the same stale rule the diff corrected in `farmserve/doc.go:32` and in the `handoff.go` header.
   - Evidence: `internal/farmserve/serve.go:316`.
   - Fix: say "or of more slots".
3. **LOW, consistency** — `docs/overview.md:1097` and `internal/gateslot/keynames.go:38`
   - Both say `gate.farm.slots` "sets the run slots the farm's server offers".
   - Under the new rule, a running server keeps a larger count that another hub names, so the farm can offer more than this setting.
   - `docs/gate-farm.md` was updated with this rule, but the overview and the key's doc were not.
   - Evidence: `docs/overview.md:1097`, `internal/gateslot/keynames.go:38`, `internal/farmserve/handoff.go:183`.
   - Fix: say the count is what a start passes the server, and that a running server keeps the larger count.

**Tool calls:**

1. A grep across `internal/`, `cmd/`, `docs/`, `pattern/` and the stencils for "another handshake version", "offers another", "slot count" and `runFarmPair(`. My context had not swept the repository for other prose describing the drain rule, or for callers of `pair`.
2. A read of `internal/farmwire/doc.go:110-116`, `internal/farmserve/serve.go:314-318` and `internal/farmserve/scheduler.go:74-82`, plus a grep of the `gatecli` tests for readers of the `pair` output. The first grep turned up these sites, and my context did not hold them.

I created no throwaway repositories.
