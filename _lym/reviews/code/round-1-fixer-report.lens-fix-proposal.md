```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out (F2 to F5), looking for cases where a proposal is itself wrong or breaks something.

**1. LOW: F2 clause in `docs/research/test-git-call-sources.md` and its index entry in `docs/research/README.md`**
The clause credits the 5,382 to 4,799 fall to three changes only: the shared reconcile hub, the merged failed-push case and the plain clone. The measured tree also folds `TestSync_CommitsEveryFileTheRenderOfABoardWriteMade` into `TestSync_Scenario` and drops the success row of `TestBoard_SetStatusPushed`, and each of those removes a fixture that runs git. `_lym/landing/summary.md`, under `## What changes`, lists all of them. A reader of the study would size the saving of hub sharing from a figure that holds other cuts too. Naming the two other changes, or saying the fall also holds them, closes it.

**2. LOW: F4 text under `## To check` in `_lym/landing/summary.md`**
The proposed replacement is a result ("started 4,799 git processes ... the halving the task asks for is not reached"). Nothing under that heading is left to check, so a reader looks for an action that isn't there. The statement belongs under a heading that names it as a measurement or a missed target.

No finding on F3 or F5. The F4 figure still matches the package's latest tier1 row (4,799, measured 13:09:58). The study's 2,753 of 4,306 bears out "largest share of the package's fixture git".

Outside my lens: the red checks suggest the Bolt's `repo_advanced` entry is recorded by both `replay.go` (`runReplay`) and `destroy.go` (`cherryPickOnto`). The F3 `Contains` assertion therefore fails only when both are gone. I did not check whether the recorder deduplicates, and this fix did not change that behaviour.

No throwaway repositories created.

Tool calls:
- `grep` of the study for its boardengine figures: my context held only its first 30 lines.
- `lym gate report --slug boardengine-broad-flow-tests`: my context held no report output.
- `jq` on that report's saved output, plus a `grep` of the study's boardengine section: the report was truncated and the section was not in context.
