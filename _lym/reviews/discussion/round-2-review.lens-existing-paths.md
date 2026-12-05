```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced every state the record adds or changes against the code that already runs.

**Paths traced, per decision**

- **D1, landing owed line** (`dobbyengine/landnotice.go:165-184`): survives the halts path. It breaks on restart in the full path: the append succeeds, then the dobby dies before the owed line is cleared, the next tick appends a second `landing` event with a new id, and the flush reports it twice.
- **D1, run level against dobby level** (`stopclass/actions.go:216-219`: `set-autonomy` covers a task's `run_settings`): breaks. A run at `full` under a dobby whose own level is `halts` stamps `delivery: batched`. Only a dobby at `full` holds a flush, so nothing ever reports the event.
- **D1, flush mark** (a never-tracked `.lym` cache): survives a restart on the same machine. A fresh machine starts at the dobby's start time and drops unreported `batched` events stamped earlier. This is stated, so not a finding.
- **D4, the Bouncer's awaits-operator stamp** (`shedadapters/bouncer.go:1778-1793`, `escalation.go:75`, `loomcli/drivewiring.go:167-172`, `sheddriver/drive.go:1066-1073`): breaks for every cause but `hard-cap`. The Bouncer stamps `AwaitsOperator` into the escalation record at any cause once the round is at the hard cap. D4's arbiter rule and its `--in-scope` widening cover only cause `hard-cap`.
- **D4, Harden-Bouncer's cap** (`loomcli/hardenwiring.go:417-431` `hardenHardCap`): survives, since D4 names it as a reader of the grant.
- **D4, the circling in-scope check** (`shedadapters/circling.go:119`): survives, since D4 widens it.
- **D5, how the driver builds its stop** (`sheddriver/driverules.go:89-145, 152-170`; `shedverbs/loop.go:333`; `shedverbs/status.go:240`): partly breaks. The driver usually builds its stop from the loop envelope, whose `hand_back` comes from the reason prefix. D5 persists the kind only beside the status.
- **D5, goto clears the status error** (`shedengine/goto.go:156, 298`): the record is silent on whether the kind is cleared with it. A stale kind survives into a later halt's read.
- **D5, Parent-Align halts** (`landingshed/handback.go:13-19` admits Parent-Align; `doc.go:31` says Parent-Align takes no parent lock): breaks. D5's re-run "under the parent lock, once per Finalize visit" has no meaning for a transient halt at Parent-Align.
- **D8, convergence reads finished runs from the prime only** (`reportcli/cli.go:87-130`): breaks. "Read in the run's own worktree" reads `beam.halt_chase_min` from a worktree a finished run no longer has.

**Findings**

1. **BLOCKING, design**, `_lym/discussion/decision-record.md:140-154` (D4). The grant only works for cause `hard-cap`, but at the hard cap the Bouncer also escalates with cause budget, stalemate or circling.
   - The Bouncer stamps awaits-operator for any cause at the hard cap (`internal/shedadapters/bouncer.go:1778-1793`).
   - The cause chain produces budget, stalemate and circling escalations without regard to the hard cap (`bouncer.go:1480-1510`); `hard-cap` comes only from 1381 and 1560.
   - D4 tells the arbiter what to do, and widens `--in-scope`, only at a `hard-cap` escalation (record lines 144-147).
   - So a granted stop of another cause reaches the arbiter with no rule; at cause budget, `budget-accept` is `none` at full. The arbiter hands on, and the grant is spent without the extra round.
   - Unverified: whether the soft-cap window can still be open at the hard cap. I did not read `windowOpen`'s definition.
2. **MEDIUM, design**, `_lym/discussion/decision-record.md:61-67` (D1). A run whose `beam.autonomy` is `full` through its `run_settings`, under a dobby whose own level is not `full`, stamps `batched` events that no flush ever reports. D1's bound of one interval's delay is then false. Evidence: `internal/stopclass/actions.go:216-219` (autonomy is settable in a task's `run_settings`); record line 61 (only a dobby at `full` holds a flush).
3. **MEDIUM, design**, `_lym/discussion/decision-record.md:56-58` (D1). Appending the hub event and clearing the owed line are not atomic. A dobby restart between them re-appends the landing under a fresh id, and the flush reports it twice; dedup by id cannot catch it. Evidence: `internal/dobbyengine/landnotice.go:176-183`, where today's order is post, record, drop.
4. **MEDIUM, design**, `_lym/discussion/decision-record.md:169-170` (D5). The kind is persisted beside the status only. The driver usually builds its stop from the loop envelope, which carries `hand_back` but no kind, and goto clears the status `Error` without saying what happens to the kind. Evidence: `internal/sheddriver/driverules.go:89-145`, `internal/shedverbs/loop.go:333`, `internal/shedengine/goto.go:156, 298`.
5. **MEDIUM, design**, `_lym/discussion/decision-record.md:174-176, 189` (D5). The re-run and its bound are worded for Finalize alone, "under the parent lock" and "once per Finalize visit". `HandsBack` also admits Parent-Align halts, and Parent-Align takes no parent lock. Nothing bounds a transient halt there. Evidence: `internal/landingshed/handback.go:13-19`, `internal/landingshed/doc.go:31`.
6. **MEDIUM, design**, `_lym/discussion/decision-record.md:212-213` (D8). Convergence runs from the prime over finished runs, which have no worktree, so `beam.halt_chase_min` "read in the run's own worktree" has nothing to read. Evidence: `internal/reportcli/cli.go:87-130`.

**Tool calls**

1. Grepped `hand_back` and `AwaitsOperator` sources: the context lacked the envelope and the awaits-operator wiring.
2. Read `bouncer.go:1770-1800`, `drive.go:1060-1080` and `drivewiring.go:160-185`: the context lacked how the awaits-operator fact is computed and read.
3. Grepped escalation causes in `bouncer.go`, and where the status `Error` is cleared: I needed the cause paths at the hard cap and D5's reset path.
4. Read `bouncer.go:1480-1565`: the context lacked how the cause is chosen near the hard cap.

I created no throwaway repository.
