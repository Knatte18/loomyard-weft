```yaml
lens: code-affected-set
outcome: reported
```

**Per change, the set found, covered or not**

1. **`gateslot.RunRecord` gains `GuardKills`** (`internal/gateslot/runlog.go:131-134`).
   - Writers: `finishTierRun` (`internal/gatecli/tierrun.go:476`) — covered (local, farm with a result, rerun after farm, each copy). `noVerdictResult` (`internal/gatecli/farmattempt.go:391-410`) — **not covered**: a finished farm result with `LowFreeSpace` drops `result.GuardKills` (F2). `mergeCopies` (`internal/gatecli/copies.go:101-158`) — **not covered**: folds copies 2..N without their `GuardKills` (F1). `copies.go:73`, `run.go:790` (carried), `build.go:81/104` (build step) — no guard runs there; nothing to carry.
   - Readers: `detachfront.longWait`, `report.go`'s `recordLabel` read other fields; Go JSON ignores an unknown key, consistent with PATTERN-tolerant-records — covered.
   - Docs: `internal/gatecli/doc.go:81-83` updated. `docs/overview.md:1041` and `internal/gaterun/doc.go:86-96` describe the guard, not the record's fields — not forced. `docs/research/speed/finalize-time-2026-12-01/report.md` is a measurement report — exempt.
2. **`gaterun.GuardKill` reshaped (`SlicePressure` → `Killed`)**: callers `memoryguard.go:348`, `stops.go:40`, `farmattempt.go:362`, `farmserve/runner.go:229` updated; tests `stops_test.go`, `memoryguard_test.go`, `tierrun_test.go` updated; `gaterun/attempt_integration_test.go:146-148` builds `GuardKill{Line: ...}`, still compiles and does not need the flag — covered.
3. **`farmwire.GuardKill` gains five fields** (`internal/farmwire/runmessages.go:100-109`): server side (`farmserve/runner.go:229-233`) and caller side (`gatecli/farmattempt.go:361-364`) — covered. `TestDecodePairing` field-name row — covered. `pairing_test.go:49` already has `//lym:seam internal/farmwire#GuardKill` — covered. `internal/farmwire/doc.go:60-61` "A change to their shape bumps ProtocolVersion" — **not followed, not amended** (F3).
4. **`gatecli/doc.go` prose**: the one repository doc listing the record's guard fields — covered, but F1/F2 paths contradict "Every tier run's record".
5. **PATTERN / commits**: no PATTERN entry names the run record's or the farm message's fields; no declared PATTERN changes this round. Both commits carry no trailers, none needed for an additive feature — covered.

**Findings**

- **F1 — MEDIUM · design · `internal/gatecli/copies.go:135-152` (`mergeCopies`)** — The merged record of a `--copies` tier run keeps only copy 1's `GuardKills`. Copies 2..N each go through `finishTierRun` and record their kills, but the fold totals counts, launches, failures, `TimedOut` and exit code, not `GuardKills`. A kill in any copy but the first is missing from the merged record, contradicting `gatecli/doc.go:81` and the goal of reading real kills from the record. Fix: append `other.GuardKills` in the fold (and clone copy 1's slice as `Launches`/`Failures` are). Evidence: `copies.go:101-104`, `135-152`; `copies.go:61` ("Each copy runs under the tier's own … memory guard"). Unverified: I did not find the record-write call site, so whether per-copy records are also written is unconfirmed; the merged `tierResult.record` is the tier result's record.
- **F2 — LOW · design · `internal/gatecli/farmattempt.go:341-358` with `noVerdictResult` (`farmattempt.go:391-410`)** — A farm run that finishes with `LowFreeSpace` (or `Refusal`) goes to `noVerdictResult`, which builds its record without `result.GuardKills`. A farm guard kill during a run that also ran short of space never reaches the record, against the same doc claim (`gatecli/doc.go:81`). Fix: carry `result.GuardKills` into `noVerdictResult`'s record when `finished`.
- **F3 — MEDIUM · consistency (repository's own rule) · `internal/farmwire/runmessages.go:100-109` vs `internal/farmwire/doc.go:60-61`** — The package doc says of the run messages: "A change to their shape bumps ProtocolVersion." The diff adds five fields to `GuardKill` (a run message) and leaves `ProtocolVersion = 4` (`messages.go:6`). The change description's defence cites Hello's `threads`, but Hello is the one message the doc lets a later build append to (`doc.go:103-105`); `GuardKill` is not, so the precedent does not apply. Fix: bump `ProtocolVersion`, or amend `farmwire/doc.go` to allow appended optional fields in run messages, in the same diff.

**Tool calls**
1. Grepped `memory_pressure`/`runner_crash`/`slice_pressure` and GuardKill mentions in package docs — to find docs describing the record's fields, which the context lacked.
2. Grepped `RunRecord` in markdown, memory-guard mentions in `docs/`, and `gaterun`/`farmserve` doc lines — to find repository docs on the record and the guard.
3. Read `docs/overview.md:1030-1060` and `gaterun/doc.go:84-100` — to check whether either describes the record and needed an update.
4. Grepped `RunRecord{` constructions and `MemoryPressure` readers — to find every record writer and field copier outside the diff.
5. Read `copies.go:40-130` — a record writer that merges copies, not in context.
6. Read the rest of `mergeCopies` (`copies.go:130-175`) and grepped for record writes — to confirm which fields the fold carries.

No throwaway repositories created.
