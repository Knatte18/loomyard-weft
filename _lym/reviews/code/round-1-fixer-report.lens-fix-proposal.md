```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out (fix-proposal lens).

**1. MEDIUM: F2 removes the only way the orch hears about a note that carries `depends_on`.**
- **Changed text:** `beam-template-triage-agent.md`, step 1 ("Leave out of every group a note that carries `depends_on`, and report it `waits`"), and the narrowed refusal line ("A refusal because a note is parked is one to escalate").
- **Case:** a bug note depends on task T, which is still open or is done but not yet pruned. `depends_on` is stripped only when the dependency is removed or pruned (`store.go:741-761`, `boardengine/doc.go:25`).
- **After the fix:** the agent leaves the note out, reports `waits` and does not escalate. The orch is never told, and nothing makes the task until the dependency is removed or pruned and a later sweep lists the note again.
- **Before:** the refusal escalated, and the orch could promote the note at once, since a promoted task keeps `depends_on` (`boardengine/doc.go:10`).
- **Scope of the harm:** the note is delayed rather than lost. The review's own summary names the old single escalation as the baseline ("where before it escalated once when due"), and its fix drops that too.

**2. LOW: the F3 text in `README.md` and `template.yaml` is now false for a `depends_on` note.**
- **Changed text:** `README.md`, "At `full` each group of notes on one package becomes one task as soon as a line lists it, a lone note included"; `template.yaml:29`, "a note a line lists is made a task, or proposed below full, on that line".
- **Why:** after the F2 change, a listed note with `depends_on` is made no task at `full`. Neither sentence carries any exception.
- **Related:** `docs/overview.md` says "bar the notes that stay notes", but neither it nor the Autonomy paragraph ("it makes each package group of the line's notes one draft darn task") names `depends_on` notes among them.

No breakage found in the F1 or F4 proposals.

Tool calls (no throwaway repositories created):
- `grep` in `internal/boardengine` and the docs for how `depends_on` is cleared and documented: my context held only the guard.
- `grep` of `store.go` and `boardengine/doc.go` around the stripping and prune rules: not in context.
- Read of `docs/overview.md:2416-2433`, the triage agent paragraph: not in context.
