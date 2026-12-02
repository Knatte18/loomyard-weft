```yaml
lens: existing-paths
outcome: reported
```

The existing-paths lens: I traced the code paths that already write, read or rerun what D1 to D6 change.

**Paths traced, per decision**
- D1, run settings: `PrepareRunSettings` runs `checkLocalDocument`, which refuses a key in the `Guard` category the way the local layer does (`internal/configreg/runsettings.go:79`; `internal/configengine/layers.go:51`). Survives.
- D1, worktree layer: a `HubWide` module has no worktree layer (`internal/configengine/layers.go:129`; `internal/gateslot/config.go:221`). Survives.
- D1, unknown-key warning and reconcile: a list is carried whole, and a template list's elements are not descended into (`internal/configengine/config.go:282`). Survives.
- D2, cache detection: the `(cached)` line already sets `noBinary`, and `Launches()` leaves such a package out (`internal/gatecli/counters.go:420` and `:262`). Survives.
- D2, `--copies`: the copies' `Launches` are merged into one record (`internal/gatecli/copies.go:148`), and D2 skips copies calls. Survives.
- D3, the run record's `Launches`, read by `lym gate report`: **breaks** (finding 3).
- D4, the landing verify's flaky rerun: it skips unjudged results (`internal/landingshed/verifygate.go:386`). Named by D4; survives if the new verdict class is checked there.
- D4, the Webster end gate's whole-verify rerun: **breaks** (finding 2).
- D4, the Weaver plan-level verify rerun: **breaks** (finding 2).
- D4, the queue-batch Finalize's bisection and fixer hand-off: **breaks** (finding 1).
- D4, the loomshed row verify (darn and burler rows): `runFailedTestsAlone` needs named failed tests, which a budget finding never lists. `Terminal` is set only by `res.Unjudged()` (`internal/loomshed/verifygate.go:202`). Survives only if budget-only is folded into that check; D4's "the way it exposes an unjudged result" covers it.
- D4, `verifytree.Verify` itself: it spawns no fixer and reruns nothing (`internal/verifytree/verify.go:363-504`). Fixers and reruns live in its callers. That is the premise behind findings 1 and 2.
- D5, a Finalize call narrowed by `--tier0-base` or `--diff`: **breaks** (finding 4).
- D5, Finalize carrying Parent-Align's pass: nothing is measured. D5's bound covers it. Survives.

**Findings**

1. **BLOCKING · design · `decision-record.md` D4.** A queue-batch Finalize does not halt on a budget-only failure. It bisects the batch and hands the run to its cold fixer. `gateChainCommit` halts only on `result.Unjudged()`; any other failure goes to `bisectBatch`. That re-gates chain prefixes, so it measures again outside D3. It also sets `OutcomeFailed` on a culprit, and "a failing run that is the caller's own lands nothing, and goes on to its fixer". D4 says Finalize halts and no cold fixer gets a budget failure. It names neither the batch path nor its bisection re-measurement. The cold fixer would then cut tests to meet a time, which is the harm D4's rationale names.
   Evidence: `internal/landingshed/finalize_batch.go:158-170` and `:177-195`, and the doc comment above `bisectBatch`.

2. **MEDIUM · design · `decision-record.md` D4.** The Webster end gate and the Weaver plan-level verify each rerun the whole verify on any failure that is neither timed out nor unjudged. A budget-only result would be re-measured by a second gate call, which runs D3's lower-of-two again, and would pass as "flaky" when that rerun comes in under. D4 gives the reruns to `verifytree.Verify` and the landing verify, and names neither of these callers. Its bound ("skips … the reruns at every site") is not met at either one.
   Evidence: `internal/websterengine/verifygate.go:577-604` (rerun, then `notes.addFlaky`, then `pass()`); `internal/weaverengine/verify.go:161-175`.

3. **MEDIUM · design · `decision-record.md` D3.** D3 says the re-run's measurements join the tier run's one record. The only per-package field there is `RunRecord.Launches`, and `lym gate report` sums `launch.ElapsedSeconds` over it. If the re-run's launches are appended, the report counts a re-run package twice and overstates its time. The record never says where the second measurement is stored apart from `Launches`.
   Evidence: `internal/gatecli/report.go:189-192`; `internal/gateslot/runlog.go:114`; `internal/gatecli/tierrun.go:358`.

4. **MEDIUM · design · `decision-record.md` D5.** D5 rests on the `finalize` key running "the whole tree … with no test held back". Finalize narrows that key with `--tier0-base`, and then tier0 runs only the diff's impacted set with `skipNames(targets.Unwatched)` applied. A narrowed tier0 run of an exempt package skips its unwatched `//lym:watch` tests. It measures low and can report the exemption droppable when the package's full time is not under the default. D5's bound excludes cached and carried runs, but not a narrowed Finalize call.
   Evidence: `internal/gatecli/scope.go:604-646`, the `share.skip` assignment; `internal/gateslot/template.yaml`, the `gates` comment ("a finalize call Finalize narrows with --diff … with --tier0-base runs tier0 over the diff").

**Tool calls**
- Searched for readers of `Launches`, `ElapsedSeconds` and `PackageLaunch`: the manifest did not show who reads the run record's per-package times.
- Read `internal/landingshed/finalize_batch.go:140-210` and `internal/gatecli/scope.go:576-650`: the manifest held only the batch's `Unjudged` line, and not the narrowing of the all-scope and `--tier0-base` scopes.
- Searched for enforcement of `CategoryGuard` and `HubOnlyWayForward`: to check whether run settings can set the new gate keys.
- Read `internal/configreg/runsettings.go:25-130`: to confirm how run settings refuse a key.

I created no throwaway repositories.
