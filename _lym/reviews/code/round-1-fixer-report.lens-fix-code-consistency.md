```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency lens over the F1 change (clearing `GateRetired` in the requires-fans refusal branch of `Call`).

No findings.

Set checked: F1's premise is the set of exits that archive the round while a `GateRetired` mark may still be set. I searched `GateRetired|archiveWholeRound|archiveRound()` across `internal/`.
- **Writers:** `markGateRetired` (`burlerfix.go:252`) is the only writer of `true`. The two writers of `false` are now the new clear (`burlerfix.go:375`) and the `DecisionsRouted` write (`burlerfix.go:386`).
- **Fix-row archives:** the refusal branch (`:378`), now cleared first. The `fixedExit` archives at `:491` and `:516`, which run after the fix call passed the clear at `:386`. `:516` is immediately followed by `markGateRetired` on purpose.
- **Review-row archives** (`burlerreview.go:414, 446, 599, 682, 705`): none writes the mark. A fix row that later meets a stale mark with no accepted review hands on to a fresh review, which is the same benign path the review's F1 describes.
- **Siblings:** the `Call` doc comment ("refuses a round with no accepted review, unless a failed gate retired that round") now holds for the refusal path. The new Warn message follows the style of `markGateRetired`'s. No test or doc sibling disagrees with the change.

Tool calls:
1. `grep -rn "GateRetired|archiveWholeRound|archiveRound()" internal/` to rerun F1's set search; my context held only `burlerfix.go:290-470` and the `markGateRetired` and `gateRetired` snippets, not the other files.

Throwaway repositories created: none.
