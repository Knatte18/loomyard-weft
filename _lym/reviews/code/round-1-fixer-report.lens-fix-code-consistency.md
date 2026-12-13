```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fix's change set for agreement with its surroundings and for complete coverage of each finding's set.

Sets left unchecked: none for F1, F2, F5, F6 and F7.

**1. LOW: F2's twin for task creation was left without the sandbox exception.**
- **Changed text:** the narrowed hub-wide bullet in `contracts/stencils/loom/loom-rubric-discussion-review.md:77-81` and the narrowed paragraph in `loom-template-discussion.md:123-127`.
- **Twin left as it was:** the text just above each still says without exception that the board refuses a run's agent that creates or promotes a task.
  - `loom-rubric-discussion-review.md:74-76`: "A Decision that files a follow-up as a task, or promotes a note, is a finding, because only the operator decides what becomes a task and the board refuses a run's agent that creates or promotes one."
  - `loom-template-discussion.md:122`: "the board refuses a run's agent that creates or promotes one."
- **Why it matters:** the diff lets the run create tasks on a listed sandbox hub, so a reviewer could flag a decision that files a task there.
- **Limit:** both sentences are framed around follow-ups on the run's own board, and F2's summary names only config writes. `sampler-template-agent.md:37` concerns the agent's own board and is fine.

**2. LOW: the new second-clone refusal in F5 names a way forward that does not apply.**
- **Changed text:** `RunMayWrite` in `internal/sandboxhub/sandboxhub.go`.
- **Problem:** for an unrecorded second clone of a listed sandbox, it now returns `false, nil`. `hubWriteRefusal` (`internal/configcli/hubwide.go:79`) then says to have the operator or orch run the write, "or lists this hub in creel.sandbox_hubs of the session's own hub". The shortname is already listed, so that second step changes nothing.

No other disagreements found:
- **F1:** the other statements of the run-session refusal that I found are covered, or are generic "step a run's session is refused" comments that stay true. `driftengine/steprun.go` concerns the run's own hub.
- **F6:** both unreadable-list refusals now end with one trailing way forward.
- **F7:** the module map has both rows.

Tool calls (3, all searches or reads; no throwaway repositories created):
- Grep for copies of the run-session refusal across `contracts`, `plugins`, `docs` and `internal`: my context held only the parent's narrower searches.
- Grep for statements of the hub-wide write refusal in the same trees: same reason.
- Read of the autonomy table in `docs/overview.md`: my context did not hold it. It covers orch rows only, so there is no finding.
