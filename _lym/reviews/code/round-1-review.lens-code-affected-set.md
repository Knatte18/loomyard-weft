```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set — per change, the set found outside the diff's lines, covered or not.

## Per change: affected set and coverage

1. **`farmLeaser.Machine()` → `Farm() (farmView, error)`** (`internal/gatecli/farmroute.go`).
   Implementers: `listenerLeaser` and the test's `recordingLeaser`, which embeds the interface and overrides only `Request` (`farmroute_integration_linux_test.go:24,32`). No other caller of `Machine()`; no leftover `acquireFarm` reference anywhere. **Covered.**
2. **`acquireFarm` removed; `placeTier`, `runWithSlots(…, held, …)`, `runInSlots` added.**
   Every `runWithSlots` caller updated: `run.go` (two sites), `copies_test.go:107`. `rerunAfterFarm` still uses `acquireSlot`, now building its holder through `tierHolder`. **Covered.**
3. **gatecli `doc.go` farm-routing passage** (doc.go:422-443): the new sentences sit inside the existing routing paragraph; the earlier "may send a tier run to the farm" wording, the eligibility lines and the fallback/rerun lines still agree with the code. **Covered.**
4. **`longWait` per host and no-verdict drop**: its doc comment and the `chooseCap` doc paragraph (doc.go:787-791) updated; `TestLongWait` rows added. **Covered.**
5. **`farmchoice.go`'s once-a-second ticker**: added to the guard's `unboundedWaitFiles` (`cmd/lym/daemonwakeups_test.go`) and to `pattern/PATTERN-daemon-wakeups.md`'s list; it spawns nothing, so the backoff rule does not apply. **Covered.**
6. **Every waiter, PriorityOther included, holds a ticket; `.yaml` description beside it.**
   Docs stating the old rule: `internal/gateslot/doc.go:26-35` and the `Acquire`/`AcquireSlots` docs in `pool.go` — updated. Searched `internal`, `cmd`, `pattern`, `docs` for remaining "PriorityOther … no ticket" text: only the updated doc.go:26 hit. Readers of the queue directory: only `priority.go` in production; the test helper `heldTicketCounts` now skips `.yaml`. **Covered.**
7. **`Holder` gains `gate_key` (omitempty)**: readers are `Pool.Holders` and the status renderers; additive, YAML decode tolerant. Gateslot doc gains a line. **Covered.**
8. **`farmwire.QueueReport` gains `Hold` (`hold,omitempty`)**: tag pin in `pairing_test.go:130` updated. The farm server's `report()` (`farmserve/scheduler.go`) leaves it empty — stated as a design decision in the summary. The status renderer (`gatecli/farm.go:281-294`) does not show it; its doc lists only slots/holders/queue, so no doc is made wrong. **Covered.**
9. **Lease request now sends a non-zero `ExpectedSeconds`**: field doc ("0 when the caller knows no figure", `runmessages.go:15`) still true; farm status already shows `expected_seconds` (doc.go:420). **Covered.**
10. **Wait record/phase naming the machine waited on at each moment**: gateslot doc line "The record of a call queued on the farm names the farm's machine" (doc.go:185) still holds. **Covered.**
11. **Repository rules / declared PATTERN changes**: the directive declares no PATTERN changes, so nothing to check landed. `PATTERN-gate-slot`'s farm-lease line is unchanged and still accurate. `PATTERN-sole-parsers` lists no gateslot queue/holder format. `PATTERN-tolerant-records` covers JSON only; the new YAML decode is tolerant anyway.
12. **Commit messages and departures**: no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer in the range, and none is needed; messages name only the repository's own subjects ("gate test", gateslot, the farm).
13. **Stencil wording**: the diff touches no stencil.

## Findings

None — no member of the affected set is left wrong.

Tool calls:
1. Grep for stale "PriorityOther gets no ticket" wording, `acquireFarm`/`Machine()` references, other queue-directory readers and `farmLeaser` implementers — the manifest lacked a repository-wide search for them.
2. Grep of docs for farm-wait wording, queue-ticket readers and the farm status renderer's queue fields — the manifest lacked `gatecli/farm.go`'s status code and the doc passages.
3. Read of `internal/gatecli/doc.go:412-445` and `internal/gateslot/doc.go:178-190` — the manifest held only the diff hunks, not the surrounding routing and wait-record paragraphs.
