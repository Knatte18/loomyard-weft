```yaml
lens: code-correctness
outcome: reported
```

Task: run the changed code of the diff case by case (code-correctness lens). No code was executed; the cases are traced by hand through the patterns.

**Branches and cases**

The only executable change is one new row in `outsideRunSteps`, with two pattern groups. The loop, the exempt kinds and the message format are unchanged, and no added path returns an error.

| Branch | Case run | Result |
|---|---|---|
| Group 1, make | "make a throwaway worktree there" beside "clone a sandbox hub" | matches, correct |
| Group 1, need | "The trial needs a worktree in the sandbox hub." | matches, correct |
| Group 1, remove | "Delete the worktrees on another hub." | matches, correct |
| Group 1, named hub | "Add a worktree in the lyt hub." | matches, correct |
| Group 1, own hub | "Add a worktree for the trial." | silent, correct |
| Group 1, verb not listed | "Use a throwaway worktree in the sandbox hub.", "Tear down the worktree in the sandbox hub." | silent, wrong (finding 1) |
| Group 1, own hub in other words | "The page needs one row per worktree of the whole hub." | matches, wrong (finding 3) |
| Group 2, add | "Run `lym fabric add trial` in the sandbox hub." | matches, correct |
| Group 2, remove | "Then `lym fabric remove trial` on the sandbox hub." | matches, correct |
| Group 2, no hub named | "Run `lym fabric add x-b1`." | silent, correct: a darn writer may make its own bench pair |
| Group 2, command after a blank line | "In the sandbox hub:", blank line, fenced `lym fabric add trial` | silent, wrong (finding 2) |
| Empty body | one empty paragraph | silent, correct |
| Note, done task, hardener recipe | returns before the row is read | silent, correct |
| Several steps in one body | `allSteps` | each step named once, in table order, correct |
| Message | worktree step alone | the "except" clause grants only config and tasks, and the step's name includes sandbox hubs, so it is correct |

**Findings**

1. **LOW, design**, `internal/boardengine/outsidesteps.go:64`
   - The verb list misses common ways to ask for the step, such as "use", "tear down" and "clean up".
   - "Try it in a throwaway worktree of the sandbox hub" also stays silent, since it has no listed verb. These requests lead to the same late refusal the task wants to prevent.
   - Evidence: the pattern at line 64, and the rule at lines 86-89 that every pattern of a group must match.

2. **LOW, design**, `internal/boardengine/outsidesteps.go:68`
   - The command group needs the hub named in the same paragraph. A hub named in the lead-in, followed by a blank line and a fenced `lym fabric add`, gives no warning.
   - Evidence: the split at blank lines on lines 34 and 83, and the per-paragraph match at line 87. The `lym config set` group at line 53 has the same limit; `lym fabric clone` at line 44 does not.

3. **NIT, design**, `internal/boardengine/outsidesteps.go:64-66`
   - `needs?` and `add` are broad beside `\bthe\s+[\w-]+\s+hub\b`, so ordinary bodies about "the whole hub" or "the same hub" and its worktrees warn of a step on another hub.
   - The hub pattern is older than the diff, and `doc.go` accepts false warnings ("it can warn on a body that only describes such a step"), so the cost is small.
   - Evidence: lines 21 and 64-66.

**Tool calls:** none. No throwaway repository was created.
