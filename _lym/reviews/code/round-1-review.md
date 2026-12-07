---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:47
    summary: The Merge danger blast radius names autonomyengine, but the diff also changes where the triage agent and the orch's triage put bundled fixes
    fix: "In _lym/landing/summary.md, under ## Merge danger, change the line `**Blast radius:** autonomyengine` to `**Blast radius:** autonomy`, the one word that covers both the release in internal/autonomyengine and the triage wording in contracts/orchrole/role-triage.md and contracts/stencils/beam/beam-template-triage-agent.md."
---

### [LOW] Blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md:47`
**Issue:** The change description's blast radius is `autonomyengine`.
The diff also rewrites the triage rule in `contracts/orchrole/role-triage.md:45` and `contracts/stencils/beam/beam-template-triage-agent.md:46`:
both drop "the project the hub's board rules name for bundled fixes" for the project `board.bundled_fixes_project` names.
A hub whose board rules name such a project but whose `board.yaml` lacks the key now has its triage agent and orch lose that placement, outside `autonomyengine`.
The door, `two-way`, holds: the key is new config with an empty default, an older binary only warns on it (`warnUnknownKeys` in `internal/configengine/config.go`), and a revert leaves the key unread.

## Focus verdicts

- `planReleases` and the bundled-fixes project's own state: its park still gates a member's release, since `qualifies` reads `Parks.Of`, which walks up to the parked project (`internal/boardengine/park.go:29`).
  Its status and beam ownership do not gate it, which matches the exception the orch role carried before `ceefcc4c0` (`ceefcc4c0^:contracts/orchrole/role-autonomy.md:185`), where the same task was released on its own with no project-state check.
  `depends_on` is the task's own and is set as for any lone task. Not a defect.
- depends_on and cycle handling: `waitsOn` keeps the project-to-member edges for the named project, so a task that waits on the project reaches each member and is never added to a member's `depends_on`.
  Members released one by one in one plan or across ticks pass through the same `reaches` guard. Not a defect.
- board.yaml without the key decodes to `""`, and the `task.Project == bundledFixes` term then repeats `task.Project == ""`, so release is unchanged.
  A binary that does not know the key warns about an unknown unit and does not refuse the load. The door call `two-way` holds; the blast radius is F1.
- Triage wording with an empty key names no project, so the alternative falls away and the task stays in the kept note's project.
  `lym config board --print` exists (`internal/configcli/doc.go:8`) and prints the hub-wide board config, and no guard row the triage agent runs under denies it: the read-only lym row is installed only for read-only launch specs.
  No rule the old text carried is dropped beyond the pointer the key replaces.
- Other statements of the rule: `docs/overview.md`, the `autonomyengine` package doc and the `planReleases` doc comment state the exception.
  `internal/heddleengine/board-policy.md` speaks of the board's own project release, which the diff leaves unchanged. No contradiction found.

## Rejected

None. Every lens returned no finding.
