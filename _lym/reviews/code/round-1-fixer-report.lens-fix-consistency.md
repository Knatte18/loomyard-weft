```yaml
lens: fix-consistency
outcome: reported
```

Task: consistency check of the fix's change set against its surroundings. I found one issue.

**MEDIUM: the arbiter bullet and the add help cover recording a call, but not ruling a finding in scope**

- **Changed text:**
  - the new bullet in `contracts/stencils/loom/loom-template-arbiter.md` ("Record no call that asks the run's agents for a whole run of the tmux tier…");
  - the new rubric sentence in `contracts/stencils/loom/loom-rubric-code-review.md` ("When the answer key itself asks for that run, raise one finding of class `decision`…").
- **Problem:** the rubric sentence now produces a `decision` finding that the board entry or record already asks for, raised at Code-Review. By then the scope is closed.
  - The arbiter stencil, two bullets below the new one, says: "There a decision finding the board entry and the record already ask for is ruled in scope with `lym loom circling continue {{.slug}} --in-scope <finding-id>`".
  - An arbiter following that line rules the whole-run finding in scope, which hands the fixer the run that `lym gate test` refuses. The new arbiter bullet forbids only recording a call.
  - The twin in `contracts/orchrole/orch-role.md` forbids both: "Never record a call, **and never rule a finding in scope**, that asks a run's agents for a whole run of the tmux tier". Review-question escalations reach the arbiter before the parent (orch-role, "Cause `decision`").
- **Also affected:** the `lym loom decision add` help in `internal/loomcli/decision.go` has the same narrower limit ("Record no call…"). The paragraph after it says to "rule an asked-for finding in with `lym loom circling continue --in-scope <id>`".
- **Possible change:** make the arbiter bullet read "Record no call, and rule no finding in scope, that asks…". Optionally widen the help sentence the same way.

I found no other stale twins. A grep for the old claims ("operator's own shell", "every agent session", "no agent session") turns up no remaining copy of the tmux-tier claim in code or contracts. The refusal string, its test literal and comment, the `run.go` doc comment, `doc.go` and the change description agree with each other.

Tool calls:
1. A repository-wide grep for the old claim phrases, because my context showed only the edited sites and a narrower earlier grep.
2. A grep and a span of `contracts/orchrole/orch-role.md` (the escalation causes), plus a grep of `role-autonomy.md`, because my context showed only lines 150–185 of the orch role.

I created no throwaway repositories.
