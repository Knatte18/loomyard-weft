```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced everything outside the changed lines that reads or describes what the diff changes.

**Per change, the set found:**

- **`rerunOnFarm`'s new `release` parameter, the local fallback and `rerunOnLocalSlots`**
  - Caller `runFarm` at `farmroute.go:375`: covered.
  - `runFarm` doc: covered. `internal/gatecli/doc.go` budget paragraph: covered.
  - Test row in `farmroute_integration_linux_test.go`: covered.
  - `docs/gate-farm.md:126-127` says the over-budget package "is run once more alone under the same lease, on the farm, before the lease is released". It is not wrong, but it omits the new local fallback. See LOW finding 3.
- **The `farmwire.Handoff.Slots` field (`slots,omitempty`)**
  - Field-name pin in `pairing_test.go`: covered.
  - Frozen-part rule in `farmwire/doc.go`: covered.
  - `DecodeHandoff` in `pairing.go:90` uses a plain `json.Decoder` with no `DisallowUnknownFields`, so an earlier server ignores the field: covered.
  - `HandoffAnswer.Draining` comment: covered.
- **`answerHandoff` drains on another slot count; `drain(string)`; the log message**
  - `farmserve/doc.go`, `handoff.go` header, `serve.go` `draining` comment, `farmdoc.go`: covered.
  - `cmd/lymfarm/main.go:12`: not covered. See finding 2.
  - `scheduler.go:79` `drainRefusal`: not covered. See finding 1.
  - `drain` has only the two `answerHandoff` callers: covered.
- **`handOff` notice text** ("speaks another handshake version or offers another slot count, so it drains")
  - `TestHandoff`'s `waitUntil` was updated to "so it drains": covered.
  - No other reader of the old text found: covered.
- **`Options.NamedSlots`**
  - Only writer is `serveOptions` in `cmd/lymfarm/main.go:252`.
  - A swapped restart re-execs with `opts.Args`, which carry `-slots`, so the value survives an update: covered.
- **`startFarmOverSSH` starts while the farm offers another count (`offersSlots`)**
  - Callers: `farmStartCmd` (`farmssh.go:399`) and pair (`pair.go:264`, `evenIfConnected=true`, unaffected).
  - `farmStartCmd` Long text and `farmdoc.go`: covered.
  - `farmStartDue` and the background start still require no connected farm, unchanged and consistent: covered.
  - `docs/gate-farm.md:194-195`: not covered. See finding 4.
  - `docs/overview.md:1092,1096`: no claim about a running server, so still true: covered.
- **Commit messages and departures**
  - `2b80dc7d6` and `27aab0661` carry `Root-Cause:` trailers naming the defects their fixes remove.
  - No `Pattern-Departure:` or `Loosened-Check:` trailers. No assertion was loosened: the drain test's third start now passes `-slots 1`, equal to the first server's count, so it checks the same refusal.
- **Declared PATTERN changes:** none declared, so nothing to land. `PATTERN-gate-farm` is untouched by the change's substance.

**Findings:**

1. **MEDIUM, consistency.** `internal/farmserve/scheduler.go:78-80`: the `drainRefusal` text still says the server drains "since a farm server of another handshake version starts on the farm machine". A slot-count drain now sends this same refusal to every queued and later lease, so the gate caller is told the wrong cause.
   Evidence: `scheduler.go:79`; `handoff.go` `answerHandoff`'s slot case calls `s.drain`, which runs `s.sched.drain()`.
   Fix: name both causes, for example "since a farm server of another handshake version or slot count starts on the farm machine".

2. **LOW, consistency.** `cmd/lymfarm/main.go:12`: the package doc still reads "When that server speaks another handshake version, it drains". It is not updated for a start that names another `-slots` count.
   Evidence: `cmd/lymfarm/main.go:12`; this diff's `serveOptions` change at `main.go:252` sets `NamedSlots`.

3. **LOW, consistency.** `docs/gate-farm.md:126-127`: the operator doc describes the budget re-run only as running on the farm under the same lease. It never says that a re-run the farm refuses gives the lease up and runs on this machine.
   Evidence: `docs/gate-farm.md:126`; `farmroute.go:402-417`.

4. **MEDIUM, consistency.** `docs/gate-farm.md:194-195`: the operator doc says "A server that already runs keeps its count, so a new count takes effect at the server's next start". The diff makes `lym gate farm start` with a differing `gate.farm.slots` drain the running server and start one with the new count, so this paragraph now contradicts the code.
   Evidence: `docs/gate-farm.md:194`; `farmssh.go:273`, `offersSlots`; `handoff.go` `answerHandoff`.

No throwaway repositories created.

Tool calls:
1. Grepped the tree for readers of the changed messages and `rerunOnFarm` callers, and listed docs naming the farm. The manifest had no tree-wide search for them.
2. Grepped `docs/gate-farm.md` and `docs/overview.md` for drain, slots and budget wording. The manifest held no docs.
3. Read the matching spans of `docs/gate-farm.md` and `docs/overview.md` to confirm their exact wording.
