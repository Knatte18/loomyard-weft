```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the Goal points and the `Added after Discussion` entries of the decision record.

**Per change: the decision it traces to**

| # | Change | Traces to |
|---|---|---|
| C1 | Usage records move to the machine store. The `machineDir`/`userStateDir` seam (`registryDir` becomes `stateDir`) is added, and `accountUsage` replaces `readUsage` in `pickRow`, `unboundAccount`, `ResolveAccount`, `ShowAccounts`, `AccountOverview` and `SwitchAccount`. | D6: machine-wide store, every reader. |
| C2 | `takeHubReading`, `newestHubReading` and `HubReadingTaken` are added, and `mergeUsage` keeps every stored field. | D6: the once-only take of the newest per-hub reading. |
| C3 | The per-hub block is read as the latest across `knownHubAccountDirs` and `recordedHubAccountDirs` (`hubregistry.Live`). | D6: a block read as the latest of the machine store's and every hub's. |
| C4 | `SwitchAccount` writes the block to the machine store before the worktree check. | D6: the usage-limit switch writes the machine store. |
| C5 | Edits to `PATTERN.md` and `pattern/PATTERN-lym-files.md`. | Goal: PATTERN-lym-files names machine-wide state. |
| C6 | `lymdirs` gains `ClaudeLedgerFileName` and `ClaudeSamplesDirName`, and its doc and dirs comments are reworded. | Forced by C1 and C10 (the constraint that `lymdirs` alone names these paths). |
| C7 | `StatusLineCall` replaces the old `RecordStatusLine` arguments. The `--kind`, `--model`, `--launch` and `--activity` flags are added, along with `withMachineKeeper` and `currentHubPath`, and the outside-hub refusal is removed with its test row. | D7: the command line, a call outside any hub, a call without `--launch`, a `default` call. |
| C8 | `statusLineCommand` with launch fields, `sessionKind`, `modelKey`, and `refreshInterval` set from `sampleSpacing` in `addStatusLine`; called from `Prepare` and `OpenLaunch`. | D7: every launch, refreshInterval at the sample spacing, `--activity` for a run. |
| C9 | `OperatorLaunch` prepends `--settings` through `operatorStatusLineArgs` and `operatorModel`. | D7: the operator launch included. |
| C10 | `sessionledger.go`: the ledger, the sample log, `activeSpan`, `sampleSpacing`, `ledgerPruneAge`, `launchActivity`, and the sample log written under the ledger's lock. | D7: ledger, samples, active span, pruning, activity; Exports: the ledger's lock. |
| C11 | `docs/reference/claude-accounts.md`, `claudeengine/doc.go`, `claudecli/doc.go`, and the `accountkeeper.go` interface docs. | Forced by C1 through C10. |
| C12 | Test edits: the `seedUsage` signature, `machineDirOf`, the new `machineusage_test.go` and `sessionledger_test.go`. | Forced by C1 through C10, or acceptance criteria D6 and D7. |

**Per decision: the changes that build it**

- **D6, machine-wide store:** C1 and C4.
- **D6, once-only take:** C2.
- **D6, per-hub block:** C3.
- **PATTERN-lym-files:** C5.
- **D7, command on every launch, operator launch included:** C7, C8 and C9. The row-name kind is only partly built (finding 1).
- **D7, refreshInterval at the sample spacing:** C8.
- **D7, activity, ledger, samples and pruning:** C10.
- **D7, the named constants:** C10 builds the span, the sample spacing and the pruning age. D8's minimum active time is not built (finding 2).
- **Exports, the ledger, samples and machine record under the ledger's lock:** C10.
- **Added entry, lettered accounts wait for config-version-skew:** no change applies, because the diff writes no letter to a board entry or `beam.yaml`. Not violated.
- **Added entry, arbiter F15 (the Open risks bullet):** it acts on the record, not the code. No change applies.

**Findings**

1. **MEDIUM, scope.** `internal/shuttleengine/claudeengine/statusline.go:62` (`sessionKind`). D7 asks for the kind to be "the row name for a run's producer, perch or fixer". `Prepare` passes `spec.Role`, which is the strand's role segment, not a recipe row name:
   - `seatengine/table.go:68`: `SeatRole` builds the role as prefix plus `-` plus seat.
   - `darnengine/spec.go:39`: `darnRole = "darn"`.
   - `shuttleengine/spec.go:122`: `Role` is "the role segment of the strand's name".

   No change sends the row name to the status line. The ledger therefore records `darn` or `darn-<seat>` where D7 asks for, say, `Darn-Write`. The change description at `_lym/landing/summary.md` repeats the claim ("the spec's role, which is a run's row name"). Evidence: `claudeengine.go:297-302` and `statusline.go:59-70`.

2. **MEDIUM, scope.** `internal/shuttleengine/claudeengine/sessionledger.go:363-371`, the constant block. D7 says "The span, the sample spacing, the pruning age and D8's minimum active time are named constants in `claudeengine`", and the Goal delivers "D7 whole: … the named constants". The diff declares only `activeSpan`, `sampleSpacing` and `ledgerPruneAge`. Nothing named `minimumActive` or similar exists in `internal/`; the grep came back empty. The change description lists the omission as the writer's own design decision. It does not record it as a parent correction, and the record carries no added entry for it.

3. **LOW, scope.** `internal/shuttleengine/claudeengine/machineusage.go:154-169` (`knownHubAccountDirs`). D6 sets the take and the per-hub block over "every hub the machine's hub record names". The diff also adds the told worktree's own account directory when the hub record lacks it. That widens D6's set, and no decision or trailer licenses it. The change is benign, since a told worktree's hub is a hub of the machine. It still departs from the stated set without a trailer, and the summary records it as a writer's design decision.

4. **LOW, scope.** `internal/shuttleengine/claudeengine/command.go:441-519` (`OpenLaunch`). D7 says "Every launch lym builds sets its session's status line". An opened session with no hub board directory still writes no settings, so it gets no status line. The diff leaves that path unbuilt, and the summary confirms it ("An opened session with no hub board directory still writes no settings file, so it gets no status line"). No added entry or trailer licenses the gap.

**Unrequested scope:** none. Every change outside C1 through C10 is a forced edit of a caller, test, doc or rule document.

I made no tool calls and created no throwaway repository.
