```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, checking that the fix covers every member of each set-shaped finding.

Unchecked list: none. I reran searches for F1, F2, F3, F5 and F8. F4, F6, F7 and F9 name closed sites already in context.

no findings

- **F1:** `battencli/dobbyreads.go` is the only non-test `TaskView{` producer the search found that builds board views, and it now sets `BoardParent` for every entry. `TaskView.Parent` consumers (`starts.go` `released` and its other `.Parent` read) are unchanged, as the review asked.
- **F2:** the `[dobby notice]` line sites are `runnotice.go`, `parked.go`, `gatehold.go`, `landnotice.go` and the front-task line at `starts.go:509`. The first four record a class. The front-task line reports a worktree-level settle failure and names no run, so it falls outside the narrowed claim. The other `Deps.Notice` and `d.post` sites carry no notice prefix.
- **F3:** the key search found no second exclusion list or comment that should also name the two new keys.
- **F5:** no remaining text in `internal`, `docs`, `pattern` or the change description calls a Sketch line `landing`.
- **F8:** the other "failed append never fails the verb" statements still hold under the added `PATTERN` sentence.

Tool calls:
1. Grep for notice and chase prefix sites, because my context did not list every line that opens with them (F2).
2. Grep for the triage and operator-only key names, to find twins of the exclusion list that my context had not shown (F3).
3. Grep for Sketch-line and every-event claims across code, docs and the change description, because my context held only spans (F5, F2).
4. Grep for `TaskView{`, `.Parent` and parent-scope wording, because producers and consumers outside the read spans were not shown (F1).
5. Grep for append-failure contract statements, because only the `PATTERN` file was in context (F8).
6. Read of `starts.go` around line 509 and a grep of every notice post site, because neither was in context (F2).

I created no throwaway repositories.
