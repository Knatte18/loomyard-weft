```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes, one concrete case each.

**Cases run**
- **Routed Stuck arm (`internal/shedengine/run.go:447-462`):**
  - Reason `"a;\nb"` stays running and gives entry `Reason`="a; b" and `StepResult.Reason`="a; b". The persisted error stays empty, because `persistRouted` passes `""`. Correct.
  - An empty `output.Reason` gives `""` on both. Correct.
  - With `pause_after` naming the row, the state is paused. `StepResult.Reason` is the pause reason and the entry keeps the producer reason, as the doc comment says. Correct.
  - A `routedState` read error returns before the persist, so nothing is written. Correct.
  - A budget-exempt Stuck that folds into the last entry (`foldsInto` ignores `Reason`) overwrites the folded entry's `Reason` with the newest one. `recordedVerdict` still sees the `Repeats` change. Correct.
- **Budget arm with `routedInCause` (`run.go:437-446`, `776-791`):**
  - The issue's sequence, a fixer Stuck routed to the bouncer whose budget is spent, names the fixer and its reason. Correct.
  - Empty history gives `""`. Correct.
  - When the latest routed-in entry has an empty `Reason`, as one an older binary wrote, it gives `""`. Correct.
  - A visit entered through an OnDone, goto, reroute or skip entry, after an earlier Stuck routed to the row, names that earlier stale Stuck. Not correct: finding 1.
  - A row whose OnStuck is itself names its own previous Stuck. That is accurate.
  - Resume after a budget halt: the next halt names the same routed-in entry, which still caused the visit. Correct.
- **`TestRun_BudgetHaltNamesTheStuckThatRoutedThere`:** walked through by hand. The fixer entry's reason folds to "gate did not pass after 2 attempts; findings: /run/gate.md". `episodeStuckCount(Bouncer)`=1, which is ≥ 1, so the run halts, and the halt text matches `wantReason`. Correct.
- **`internal/shedadapters/bouncer.go:571,575`:** the log and reason text change only. Correct.
- **`StepResult.Reason` set on a running step:** `internal/shedverbs/loop.go:452` continues on `continue==true` before it reads the reason. `loomcli/halt.go:163` reads the reason only on blocked or done. No misreport.

**Findings**

1. **MEDIUM, class `design`, `internal/shedengine/run.go:776-791` (`routedInCause`).**
   A budget halt can name a stale Stuck that did not route the run into its current visit.
   - The scan walks back across every entry and returns the latest Stuck with `RoutedTo == row`. It never stops at the entry that actually began the current visit.
   - A Done routed by OnDone (appendHistory("") leaves `RoutedTo` empty, `run.go:478`), a goto entry (`goto.go:168` and `305` carry no `RoutedTo`), a reroute entry (`reroute.go:59`, outcome reroute) and a skip are all passed over.
   - The recipe enters `Code-Bouncer` both through OnDone and through the fixer's OnStuck (`internal/loomrecipe/testdata/tapestry-rows-before-motif.yaml:462`, `575`, `579`).
   - Failing sequence: `Code-Burler-Fix` gate fails (reason R) and routes to Bouncer. The run later re-enters Bouncer through an OnDone edge, a goto, or a later generation or episode. When Bouncer then exhausts its budget, the halt says "Code-Burler-Fix routed here stuck: R", which is a cause that did not lead to this halt.
   - Fix: take the cause only from the entry that brought the run to the row. Walk back over the row's own entries that kept the run at the row (halts with empty `RoutedTo`). Name the first remaining entry only when it is a Stuck with `RoutedTo == row` and a non-empty `Reason`, and return `""` for anything else, such as a Done, goto, reroute or skip.
   - Evidence: `run.go:779-790`, `run.go:478`, `goto.go:168`, `reroute.go:59`, and the yaml lines above.

No other correctness findings on the changed lines.

**Tool calls**
1. grep `goto.go` for `RoutedTo` and `OutcomeGoto`: to learn whether goto entries carry a route target. Also grep for "way forward:" parsers, to check whether a second way-forward clause in the halt text breaks a reader. Neither was in the manifest.
2. `pawlwiring.go:390-420` and the `bouncerrows.go` edges: to read what the found "way forward" cut parses (land refusals only, unrelated) and how Bouncer rows are wired.
3. grep the recipe yaml for `Code-Bouncer`: to confirm which edges enter the bouncer row. The manifest held no recipe rows.

I created no throwaway repository.
