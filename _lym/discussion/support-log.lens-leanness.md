```yaml
lens: leanness
outcome: reported
```

Task: a leanness review of the decision record and support log, looking for content to move or cut.

- **LOW — D4 Rationale.** The text says "per the support log's count of recent transcripts", but the plan writer never reads the support log, so the reference leads nowhere. Evidence: the discussion spec says the support log is read only by the discussion review. Fix: state the fact in one clause, for example that commits are mostly `-m`, `-F` and `-am` and adds are mostly paths and `-A`. Otherwise drop the pointer.
- **LOW — Constraints.** Several bullets restate a decision rather than add a constraint:
  - `PATTERN-cli-cobra` repeats D1's "cobra verb under the one root".
  - `PATTERN-lym-files` repeats D1's "named by `internal/lymdirs`".
  - `PATTERN-engine-parity` repeats D1's "same channel".
  - `PATTERN-gitrepo-client-boundary` repeats D7.

  Evidence: Say it once (prose rules). Fix: keep each fact in its decision, and keep in Constraints only what no decision states, such as the tenter grant semantics and the git 2.53 layout fact.
- **LOW — D10, the second sentence.** "The checked verbs write nothing there: …" is exploration narrative. Completeness test: the claim that no other in-tent lym verb writes the code store is a premise the plan relies on, so keep it as one compressed clause. Move the list of what was checked to the support log, which already holds it in Turn 1.
- **LOW — D5 Rationale.** "so it needs no detached runner or join" argues against an alternative that was not chosen. Rejected alternatives belong in the support log, and Turn 2 Q8 already records this one. Fix: cut the clause.
- **LOW — Auto-mode assumptions.** Each bullet restates a decision word for word, with its D-number. The spec requires the section, so this is no exclusion finding. Making each bullet name only the assumption and point to its decision would keep it from becoming a second copy that can drift.
- **LOW — Notes for the plan writer, the shell guard bullet.** It repeats D4's `--amend` refusal and adds only that the shell guard does not see programs. Fix: cut it, or fold that one point into D4's Bound.
- **LOW (other, emphasis) — Acceptance criteria, the Figure bullet.** It sets the measurement "on the trial hub's task worktree". The run itself cannot reach the trial hub `lyt`, since only the orch drives that trial. A local task worktree would make the figure one the run can state. This is outside the leanness lens; it is recorded only for emphasis.

No BLOCKING or MEDIUM findings: the Goal, Scope and Decisions carry requirements the plan needs, and nothing there is pure deliberation beyond the items above.

Further tool calls: none. My context already held the two files, the rubric and the spec.
