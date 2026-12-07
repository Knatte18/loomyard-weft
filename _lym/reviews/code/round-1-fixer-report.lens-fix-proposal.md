```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out (F2–F5).

**LOW** — F4 (`internal/fabriccli/roleguard.go` header and the `sandboxedRoleRefusal` doc) and F5 (`_lym/landing/summary.md`, `**Blast radius:** hub`)
- **Summary:** both proposals apply "Only if F1 keeps the widening", and no ruling on F1 has arrived, so a later "Revert" ruling would leave them wrong unless they are undone too.
- **Evidence:** F4 and F5 say "If F1 reverts, no change" and "leave profiles". F1's revert list was written against `f944a2b4b` and does not name commit `c8c1983f8` or the blast-radius line. Both edits are right for the code as it stands. The fixer-report should say that they depend on F1 being kept.

No case found against F2 or F3. F3 extends the full-autonomy release sentence to `driver` tasks that state a cap. Trials were already `research` tasks under that rule (`.claude/skills/board-policy/SKILL.md:56`), so this releases no new class of work.

I made no tool calls and created no throwaway repositories.
