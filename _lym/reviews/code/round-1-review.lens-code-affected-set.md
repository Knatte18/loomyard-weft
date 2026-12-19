```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I checked everything that calls, reads or asserts it.

**Per change: the affected set, and whether the diff covers it**

1. **`lym approve` asks for the yes on every form, and refuses with no terminal** (`runApprove`, with `approvePending` removed).
   - Covered: `docs/gate-farm.md` lines 168–175, 401 and 429; `pattern/PATTERN-peer-join.md`; `internal/peercli/doc.go`; the help text in `cli.go`; the `cli_test.go` rows.
   - The way forwards in `join.go:21,106,122,125`, `list.go:31`, `pending.go:35,40`, `discovery.go:242`, `farmserve/link.go:188,417`, `farmserve/entry.go:49,148`, `farmserve/peers.go:93,99`, `farmlacking.go:61-62`, `provision.go:323-324`, `farmpeer.go:105-183`, `slackbridge.go:148,154` and `machinemail.go:284` all stay valid at a terminal. None says the `--offer` approval asks nothing.
   - `gate-farm.md:415,417` still reads right.
   - No leftover reference to `approvePending`. No test outside the package calls `terminalConfirm`.
   - Covered.
2. **Hub choice with no `--hubs`, and the no-hub refusal.**
   - Covered: `gate-farm.md:53-56,474`, `PATTERN-peer-join.md`, `doc.go`, and the `--hubs` flag text in `cli.go`.
   - The help `Long` says only "lists the offer's hubs and those accepted already". It does not say that a change of an approved peer lists its accepted and declined hubs. That is an omission, not a false statement, so I raise no finding.
3. **Slot capacity default** (the `--slots` default goes from 1 to 0, then `slotCapacity`; `default_slots` now carries the capacity).
   - Covered: `gate-farm.md:57-62,804`, `doc.go:55-58,66`, and the `cli_test.go` assertions at :305 and :590.
   - The one other reader of `default_slots` is the research report `docs/research/peer-machines-live-trial.md:76-78`, which is a measurement record and stays as it is.
   - Not covered: the help `Long` names only two sources (finding 2).
4. **`gateslot` keeps `RetiredFarmSlots`, and its warning text changes.**
   - Covered: `gateslot/doc.go:168-170`, the `config_test` row, and `linkedHub` with `liveHubs` in `link.go`.
   - The `ConfigSpec` comment at `config.go:306` and `docs/overview.md:1380` still read right: the key is retired, a machine file may hold it, and reconcile drops it elsewhere.
   - Covered.
5. **New `lym version` module (`internal/versioncli`).**
   - Covered: the `main.go` mount, the root's Available modules list (checked by `cmd/lym/clitree_test.go:152`), the `registration_test.go` walk over `internal/`, the `docs/overview.md:420` tree line, and the sandbox S14 `**Covers:** version` line for `sandbox_coverage_test.go`.
   - Not covered: the "Package naming" deviation list in `PATTERN-cli-cobra` (finding 1).
6. **`ownUserOfferNote` wording** (`verbs.go`).
   - Its only reader is the own-user output, which is prose.
   - Covered.
7. **Commit messages and departures.**
   - No `Pattern-Departure:` and no `Loosened-Check:` trailer in the range.
   - The `Root-Cause:` trailer on 57cbf65 is the scope lens's to judge.
   - The first commit's statement that the cap is "the largest gate.slots of its live hubs" is superseded by the next commit in the same range. That is history, so no finding.
8. **Declared PATTERN changes.**
   - The directive declares none, so this raises nothing.
   - The edit to the `PATTERN-peer-join.md` background matches its Rule line, and the `PATTERN.md` entry stays accurate.

**Findings**

1. BLOCKING, class consistency.
   - Location: `pattern/PATTERN-cli-cobra.md`, "Package naming" section.
   - Summary: `internal/versioncli` is a `<module>cli` with no `versionengine`. It calls `buildvcs`, `buildinfo`, `netstate` and `lymrelease` directly (evidence: the imports in `internal/versioncli/version.go`, diff 006 lines 1252–1257). The section's rule is that `<module>cli` imports `<module>engine`, and it lists every module that departs from that, such as `machinecli`, `quarrycli` and `sandboxcli` with "no engine package of its own".
   - Fix: add a `versioncli` bullet to that list in the same diff.
2. LOW, class consistency.
   - Location: `internal/peercli/cli.go`, the approve `Long` (diff 004 lines 769–771).
   - Summary: the help names only two sources for the slot capacity: "the retired gate.farm.slots a machine file still sets, else the largest gate.slots of its live hubs". It leaves out the hardware-thread fallback that `slotCapacity` uses with no live hub (`approve.go:342`). `docs/gate-farm.md:61` and `doc.go:58` both state that fallback.

**Tool calls**
1. A grep of the `peercli` tests for `terminalConfirm` and `terminalAsk`, the approve mentions in `gate-farm.md` outside the hunks, and `overview.md`. I needed callers of the changed confirm signature and the surrounding doc prose.
2. The `registration_test.go` walk, `gate-farm.md:790-806`, and a search for stale `approvePending` or "asks nothing" approval prose. I needed to confirm the module oracle and the unchanged slot doc.
3. A grep for `farm.slots` descriptions outside the diff. I needed the other readers and descriptions of the retired key.
4. The `ConfigSpec` comment at `config.go:300-312` and `overview.md:1376-1384`. I needed to judge whether the retired-key prose went stale.

I created no throwaway repository.
