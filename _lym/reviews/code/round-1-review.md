---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/outsidesteps.go:64
    summary: "The worktree step's verb list misses common ways to ask for the step, such as running the trial in a throwaway worktree of the sandbox hub or tearing one down there, so such an entry is written with no warning."
    fix: "In internal/boardengine/outsidesteps.go, line 64, the first pattern of the worktree step's first group, add these alternatives inside the outer parentheses, after `set(s|ting)?\\s+up`: `|spin(s|ning)?\\s+up|tear(s|ing)?\\s+down|clean(s|ed|ing)?\\s+up|(throwaway|temporary|scratch)\\s+worktrees?`. Leave the group's worktree and other-hub patterns and the command group as they are. Do not add bare `use`, `run` or `start`, which match ordinary prose. No new test row is needed: the existing rows cover the group, and the test-economy rule admits a row only for a critical case or one that broke before."
---

The change does what the board entry asks. A task body that asks its run for a worktree on another hub now gets the steps warning when the entry is written, and what a task session may do is unchanged.

I ran the `TestStepsWarning` and `TestFileRaddle` tests through `lym gate test ./internal/boardengine`: 49 passed, 0 failed.

### [MEDIUM] The worktree step misses common ways to ask for it

**Location:** `internal/boardengine/outsidesteps.go:64`

**Issue:** The phrase group warns only when the paragraph holds a listed verb: add, create, make, need, remove, delete or set up.
I ran the three patterns over sample bodies with `grep -P`. These gave no warning:

- "Use a throwaway worktree in the sandbox hub for the trial."
- "Run the trial in a throwaway worktree of the sandbox hub."
- "Tear down the trial worktree in the sandbox hub."
- "Spin up a worktree on the sandbox hub."

Each asks for a step `sandboxedRoleRefusal` in `internal/fabriccli/roleguard.go` refuses.
The run would then meet the limit only at run time, which is the case the board entry describes.
With the alternatives in the `fix` added, all four warn.
"A worktree on another hub keeps its lock." and "The list shows every worktree of the sandbox hub." stay silent.
"Start a worktree in the sandbox hub" still gives no warning, since a bare "start" matches too much ordinary prose.

## Focus entries settled

- **What the patterns match and miss:** F1 holds the misses worth a fix. The others are under Rejected.
- **The warning text:** accurate and clear for the worktree step. Its exception grants only config writes and task creation, and the step's own name says a sandbox hub is included. The operator or the hub orch is named as the one who takes the step.
- **The stated refusal against the guard:** they agree. `sandboxedRoleRefusal` refuses `add` and `remove` to every task-session role but the driver and the orch. It never reads `creel.sandbox_hubs`. Its bench-pair exemption covers only the writer's own hub, and its sandbox-root exemption only a hub the run made in its own worktree.
- **The tests:** the changed `allSteps` body covers the phrase group, and the new row covers the command group. The rows that share `allSteps` still check what their names say.
- **Other places that list refused steps:** none is made wrong by the diff. `loom-fragment-run-limits.md` lacks the worktree step; see Rejected.

## Rejected

- **A hub named in one paragraph and a fenced `lym fabric add` in the next gives no warning** (code-correctness, LOW). Matching within one paragraph is the check's existing rule, held by the row `WordsSplitAcrossParagraphsAreSilent`, and the `lym config set` group has the same limit. Matching the command alone would warn on a darn writer's own bench pairs, which the guard admits.
- **Broad words such as "add" and "needs" warn on bodies that only mention a worktree and "the whole hub"** (code-correctness, NIT). The hub pattern is older than the diff, `doc.go` accepts a warning on a body that only describes a step, and the warning refuses no write.
- **A hub given only by its short name, such as "in lyt", is missed** (handler). `otherHubPattern` has this limit for every step, and the diff does not change it.
- **`loom-fragment-run-limits.md` does not list the worktree step** (handler). The goal asks for the limit where a board entry is written, and this fragment is for a run's own writers and reviewers. It also leaves out cloning a hub, which the warning already named.
- **No row for `lym fabric remove` and no silent near-miss row** (handler). The test-economy rule admits a row only for a critical case or one that broke before, and a wrong warning is neither.
- **No `Root-Cause:` trailer** (handler). The board entry is labelled `enhancement` and asks for a limit to be stated, not for a bug to be fixed.
