```yaml
lens: code-correctness
outcome: reported
```

Task: run the changed code of this diff case by case, under the code-correctness lens.

**Cases run**

`terminalGateStop`:
- **Budget stop with no merge** (`<stop>; way forward: … .\n\nFull log: /v.log\n\nLog tail:…`): the lead is the one paragraph, the final `.` is trimmed, and the path is cut at the newline. Correct, same as before.
- **Merge note (`moved`), then a budget or unjudged stop:** the result holds the note, the stop, its way forward and the path. Correct; the old code returned only the note.
- **Merge refused, failed or left the tree as it was (`!moved`):** the result holds the note, the budget stop and the path. Correct.
- **CPU watchdog paragraph ahead of the log line:** it is now kept. It is one fixed sentence and quotes no log. Correct.
- **Red-first timeout, unjudged or default stop:** each is a single paragraph ahead of the log line. Correct. No `BurlerFix` row in the recipe output I read showed this gate.
- **No `Full log:` line** (the drift gate's `unchangeableFindings`): `hasLog` is false, so the whole text is returned on one line. That text is one newline-joined block with no blank line, so the old code returned the same. Correct.
- **Skipped fix** (`checkGates` trims the findings): the inner `\n\nFull log: ` survives the trim. When the path ends the text, the cut finds no newline and returns the whole path. Correct.
- **Empty reason:** it would return `""`, but `fixedExit` never calls the function with one. Not reachable.
- **Log text that itself holds `Full log: `:** it comes after the first match, so it is left out. Correct.

`haltOnTerminalGate`, whose budget check now sees the whole lead:
- **Budget stop behind a merge note, report passes:** the round is kept and a resume hands it to judgment. Correct.
- **Budget stop behind a merge note, report missing or invalid:** `fixerReportPasses` returns false, so the report is archived and the fixer runs again. Correct.
- **Unjudged stop behind a `moved` note:** neither the note nor `UnjudgedStop` holds `BudgetStopLead`, so the report is archived. Correct.
- **`!moved` note:** the gate reaches it only when `BudgetOnly()` holds, so a budget match there is always a true one. Correct.

The diff adds no error path.

**Findings:** none.

**Tool calls** (5):
1. Searched for `unchangeableFindings` and the drift gate's callers: the manifest had only its terminal result.
2. `internal/shedrecipe/entries_burler.go` and a search of the recipes: which gates a `BurlerFix` row takes.
3. Searched for `ParentMerge` callers and read `BudgetFindingLines`: whether text put into the lead can span paragraphs.
4. `internal/driftengine/check.go` and `internal/shedrecipe/entries_gate.go`: the drift gate's text shape and the gate vocabulary.
5. The recipes' fix rows and `internal/landingshed/parentmerge.go`: the rows' gates and the wording of merge refusals. I did not read the resolver's own `merge.Reason` text.

I created no throwaway repository.
