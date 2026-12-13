```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fix carried out (fix-proposal lens).

1. **LOW**: `internal/dobbyengine/autonomycells.go`, `removedAutonomyRows` and the skip in `CheckAutonomyCells` (F1).
   - **Summary:** The skip admits new writes of the removed row, not only leftovers.
   - **Case:** `lym config beam --set autonomy_cells.deploy@full=orch`, or `deploy@bogus=anything`, passes the check, is written, and is then ignored with no `Refused` entry, so `lym beam autonomy` shows nothing. Without F1 it was refused with "names no cell".
   - **Evidence:** `CheckAutonomyCells` sees only the stacked layers and skips every name whose action is `deploy`, without looking at level or value.
   - **Note:** No narrower check is available there that tells a new write from a leftover. The `removedAutonomyRows` comment ("A leftover override of one is ignored") does not say that a new one is accepted too. `internal/configcli/doc.go:87` ("refuses an override of `beam.autonomy_cells` outside what its row allows") stays loosely true only because the removed row no longer exists.

2. **LOW**: `internal/orchcli/doc.go`, the relaunch-prompt sentence (F4).
   - **Summary:** The extended sentence says the prompt names the beam's stop button unconditionally, but the prime's orch gets only the hub half.
   - **Evidence:** `contracts/stencils/orch/orch-template-exit-relaunch.md` wraps the `lym beam stop` clause in `{{if .beam}}…{{end}}`, and `.beam` is empty for the prime. The doc's own section covers the relaunch "in the prime and in a beam".
   - **Possible wording:** "…tell the operator, in a beam, that … ends a beam, and in every relaunch that the stop button on the prime's status bar ends the whole hub."

I found nothing wrong with the F2, F3 or F5 proposals.

Tool calls:
- `grep` of `internal/configcli/doc.go` around line 87: my context held only the first line of that sentence.
