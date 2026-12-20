```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed (F1, F2, F3, F4, F6–F11).

**1. MEDIUM. F2/F10, `gateStop` in `finalize_batchgate.go`: a lone gate that fails because of the code, before any tier runs, now halts and blames the farm.**
- `lym gate test` answers scope-derivation errors with `output.Err`, which gives the error envelope with no tier line and no failure report (`run.go:166-179`).
- Those errors include the guard-scan refusal (`scope.go:434-435`, `685-686`, `751-752`), a failed impacted-set derivation (`scope.go:688`, `754`) and "fix the module until go list ./... succeeds" (`scope.go:365`).
- Case: the merge-in leaves a test file the guard scan refuses. `failedWithNoFailingRun` answers true.
- Before this fix the merge fixer repaired it. Now the run halts `no-failing-run` (transient), with a reason naming a farm, and spends no fixer attempt.
- The F10 envelope requirement does not separate these from a farm refusal. The batch path had this behaviour before the fix; the lone path is new.

**2. MEDIUM. F2, `gateAndFix`: the new halt runs before `landedWhilePreVerifying`.**
- Case: a pre-verify gate fails with no failed run while a leader's batch lands this run.
- `gateStop` halts the already-landed run, and `haltNoFailingRun` holds its entry.
- Before, `runFixer` checked `landedWhilePreVerifying` first and returned nil, so the run finished its landing.
- The `gateAndFix` doc ("returns nil too ... when a lock holder's batch landed the run during a lock-free gate") no longer holds for this case.

**3. MEDIUM. F3, `finalizeOnFarm` through `asksForFarm` (`farmchoice.go`, `farmroute.go`): true on hubs with no farm.**
- `placeOn` is set only inside `if farmcore.MayStartListener(listener)` (`run.go`), so on a farm-off hub it is `""`, which is not `local`.
- `asksForFarm()` is then true for every `--gate finalize` call with no `--host`.
- `placeRun` then runs `printLine(stayLine(run, "gate.farm.enabled is false"))` on every finalize tier run, where it printed nothing before.

**4. LOW. F3, `farmdoc.go`: the later paragraph is stale.**
- "A barred run prints why only under `--host farm`, a farm `beam.gate_host` or an upkeep call with no `--host`" omits the finalize call.
- So does "It expects the farm by its `--host` or `beam.gate_host` of farm, ... farm-first, or its upkeep key."

**5. LOW. F1, `Entry.Held`: nothing clears a held entry of a run that is never resumed.**
- `Prune` now skips it. The removal I saw in the landing path is `pushParent`'s, on Done.
- A later run under the same slug would take the old `JoinedAt` through `Join` and sort ahead of every waiting run.
- I did not search for a teardown path that removes queue entries.

I found no breakage in F4, F6, F7, F8, F9 or F11.

Tool calls, both for facts my context lacked (I created no throwaway repository):
- `grep` of `output.Err` and `go list` in `gatecli/run.go` and `scope.go`: which refusals print an envelope before any run.
- `sed` of `run.go:152-195` with a `grep` of `scope.go`'s error returns: whether scope derivation errors are code-caused and reach that envelope.
