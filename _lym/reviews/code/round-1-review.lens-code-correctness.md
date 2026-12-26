```yaml
lens: code-correctness
outcome: reported
```

Task: lens code-correctness, taking a concrete input through each function and branch the diff adds or changes. I traced these by reading; I ran no code.

**List: function or branch, case run, result**

- `sectionSpan`
  - Empty body gives (-1, 0). Heading absent gives start below 0. Goal section last gives end = `len(body)`. CRLF or trailing spaces still match. A `# x` inside a fence is ignored. Correct, and its heading rules agree with `bodySection`.
- `setBodySection`: heading absent, in the middle, and last behave as before the refactor. Correct.
- `goalViewOf`
  - Non-project and root (empty Kind) give nil. No heading and no approval gives nil. Correct.
  - Approved with the heading gone, `## Goal` twice, and no checks each give a fault view with non-nil `Checks`. Correct.
  - `StandingOf` failing alone cannot happen after `ParseGoal` succeeds. The error would be shown, not swallowed. Correct.
- `goalStateText`
  - Unapproved, reached, done but not reached, stalled, own park, inherited park, hours plus stall: correct.
  - Approved with a nil budget reads "0 of 0" limits, which matches `StartRefusal`. Correct.
  - **Approved project inside another approved project whose budget is used up: wrong (finding 1).**
  - **Last allowed evaluation or run still in flight: misleading (finding 2).**
- `goalProgressText`: no evaluation, one passed and one failed, accepted should, not tried, reworded check. Correct. After a withdrawn approval it counts the old answers, as `lym board goal` does.
- `goalCheckText`: empty answer, regressed, accepted while failed, accepted and passed. Correct.
- `goalUsedText`: nil budget, before approval (zeros), approval time in the future (hours 0). Correct.
- `headingEnd`, `sectionLines`, `pageLines`
  - Nil receiver and fault view (one line through `cellText`): correct.
  - Heading level at the cap of 6: correct.
- `besides`: nil, fault, goal first, middle, last, and an otherwise empty body. `start` is never below 0 without a fault. No other body text is lost. Correct.
- `closedFence`: no lines open, closed fence, `## Checks` before a `## Goal` whose fence stays open. Correct.
- `shiftedBodyLines`: top 1+1, top 7 (level 6), no headings. Correct.
- `fileHeader`, `projectSection`: no goal gives the same lines as before; goal and fault as above. Correct.
- `viewProjects`, `ListTasksBrief`: root gives a null goal, a note gives no mark, a done project gives a mark. Correct.
- `RenderCompact`: empty mark adds nothing; a mark stands before the status. Correct.
- `board.html` `projectView`: null goal, fault with empty text (`markdownToHtml('')` gives an empty string), markup in the goal (escaped before `innerHTML`). Correct.
- `boardpanel.go` `projects`: nil goal, and empty text on a fault. A `renderMarkdown` error is returned, not swallowed. Correct.
- `doneProjectEntry`: nil goal and goal set. Correct; its row offers no edit form that could save the changed title.
- `templates/board.html`: nil goal with `and`, folded, fault, and the `else` branch keeping the dot. Correct.

**Findings**

1. **MEDIUM, design**, `internal/boardengine/goalview.go#goalStateText`
   - Summary: a goal project under another goal project whose budget is used up or stalled reads "working towards it", although every start under it is refused.
   - Case: `outer` is approved with runs 30 of 30. `inner` has `project: outer`, is approved, and has used 0 of 10 runs. `goalStateText(inner)` reads only `UsedUpLimits(inner)` and the parks, finds no stop, and returns "working towards it".
   - Evidence: `goalbudget.go` `StartRefusal` loops over `g.approvedAbove(task.Slug)` and refuses on any project above with a used-up limit, "done or not". `countGoalRun` calls the same check. `ApproveGoal` in `goalapproval.go` does not refuse a nested approved goal. The mark already names an inherited park, so the inherited budget is the one missing inherited stop.
   - Fix direction: pass `Goals` to `goalViewOf` (`boardView.goals` and the `goals` in `ListTasksBrief` are both at hand). Add a stop such as "the budget of outer" for each project in `approvedAbove(project.Slug)` with used-up limits. A row or assertion in an existing goal test can hold it.

2. **LOW, design**, `internal/boardengine/goalview.go#goalStateText`
   - Summary: the mark says "stopped by the limit on evaluations, 5 of 5" from the moment the last allowed evaluation starts, while that evaluation still runs and may settle the goal as reached. The same holds for the last allowed run.
   - Evidence: `countGoalRun` in `goalbudget.go` counts a start when it is claimed, and `UsedUpLimits` keeps a limit once used equals limit. lym's own message for this state is "its running tasks land, and no new one starts" (`internal/dobbyengine/reachedbudget.go`, `tellReachedBudget`).
   - Fix direction: while a task under the project has a run status, word the mark so it says that running tasks still land, for example "stopped by the limit on evaluations, 5 of 5; its running tasks still land".

**Tool calls**

1. Read `internal/dobbyengine/reachedbudget.go`, `internal/battencli/dobbyreads.go` lines 838-880 and `internal/hubview/boardforms.go` lines 447-480 in one call. My context held only grep hits for these, and I needed lym's wording for a reached limit with runs in flight, how a parent's budget holds a start, and whether a done project's row can write its title back.

I created no throwaway repository.
