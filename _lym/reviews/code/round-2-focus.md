---
round: 2
focus:
  - "contracts/orchrole/role-autonomy.md, section 'Releasing every other note': do the stated occasions for reading the board reach every orch that stands at `beam.autonomy` full, including a beam's orch and one switched to full mid-session? Check them against internal/dobbyengine/doc.go, internal/dobbyengine/triage.go, internal/dobbyengine/template.yaml and internal/beamcli/autonomytoggle.go, and check that _lym/landing/summary.md claims no more than the code bears out."
  - "contracts/orchrole/role-autonomy.md, same section: do the depends_on rules chain tasks that touch one package, including tasks and draft tasks made or released within one pass?"
  - "contracts/orchrole/role-autonomy.md, same section: is there one consistent rule for releasing a note or draft task that belongs to a project? Check it against internal/boardengine/projectrelease.go, the amended board entry and _lym/landing/summary.md."
  - "contracts/orchrole/role-autonomy.md and internal/heddleengine/board-policy.md: do the two agree on when a research note, bench, spike or exploration may be released under full autonomy, including any cap on runs its body must state?"
  - "contracts/orchrole/role-autonomy.md, same section, with internal/dobbyengine/triage.go: how are bug notes and other notes filed before full autonomy was set treated, and does the text state it? Also settle whether a note whose depends_on reaches an entry waiting on something outside lym can be released."
  - "contracts/orchrole/orch-role.md and contracts/orchrole/role-autonomy.md: do they agree on who releases a board note for a code fix under full autonomy?"
---

The entries cover the areas where the release rules are open to being incomplete or inconsistent.
