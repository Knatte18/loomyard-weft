---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: contracts/stencils/darn/darn-fragment-report.md:19
    summary: The no-runner case shares the rule-conflict branch, so the writer is told to name a rule when none is in conflict, and with no parent it is not told who runs the program.
    fix: "In contracts/stencils/darn/darn-fragment-report.md, split the sentence \"A run the body asks for may break a standing rule it does not lift, or the body may name no runner.\" into two cases. For a run that breaks a standing rule the body does not lift, keep the ask-parent text naming the rule, and keep the no-parent text that the standing rule wins. For a body that names no runner, have the writer ask its parent who runs each program and from which directory, with the same `lym creel post --parent --expect-reply \"<text>\"` call, and end its turn to wait. With no parent, the writer runs the program itself from its own pane under every standing rule, and the report names that choice."
---

### [LOW] No-runner case reuses the rule-conflict question

**Location:** `contracts/stencils/darn/darn-fragment-report.md:19`

**Issue:** Lines 19–23 merge two cases: a run that breaks a standing rule the body does not lift, and a body that names no runner.
The shared instruction "ask your parent which wins, naming the rule" fits only the first case.
With no runner named, no rule is in conflict, so the writer has nothing to name, and the question that fits is who runs each program and from where.
With no parent, "the standing rule wins" leaves the runner undecided.
The likely reading is that the writer runs the program itself under every standing rule, but the text does not say so.

## Rejected

- MEDIUM design from lens:code-correctness and lens:code-affected-set: they say a body may lift "the ban on processes started from the shell" although the ban is written only as the `tmux-script` guard's steer. That premise is false. The ban is standing prose in `contracts/stencils/darn/darn-fragment-make-change.md:20-24` and `darn-fragment-make-change-gated.md:45`: "Never learn it from processes you start in the shell, and never start a background or detached process from it". A body can lift that prose for its trial programs. The guard row that refuses a raw `tmux` or `script` is separate, and the passage keeps it with "no body lifts a shell guard", as does the policy's "every shell guard", so the two sentences do not contradict.
- LOW consistency from lens:code-affected-set: the orch's full-autonomy release condition (`contracts/orchrole/role-autonomy.md`, and the unchanged release line in board-policy.md) checks only the cap on runs, not the runner. The board entry asks that the research entry state who runs its programs and which rules it lifts. It does not ask to change when the orch releases one. A body that misses the runner still reaches a writer the new passage tells to ask its parent. Widening the release gate would go past the entry's scope.
