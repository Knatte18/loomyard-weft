---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Fixer report, code round 1

## What changed

- F1 (`8f874ff72`): `plugins/ly/skills/board-policy/SKILL.md` names jacquard or darn as the recipes raddle chooses for a part.
- F2 (`1d2c7c489`): `contracts/orchrole/orch-role.md` lists jacquard among the inner runs batten seeds.
- F3 (`be035a329`): `docs/overview.md` lists jacquard among the loom runs whose fixer escalate halts with `EscalateStopPrefix`.
- Self-check follow-up (`c39c6ec6a`): the other statements of the same two lists now name jacquard.
  They are in `contracts/orchrole/role-landing-halts.md`, `contracts/orchrole/role-beams.md`, `contracts/specs/landing-fixer-report-spec.md`, `contracts/specs/loom-status-spec.md`, and comments in `internal/landingshed`, `internal/battenshed` and `internal/battencli/wire.go`.
- Line-break repair (`04e9508db`): rewrote the comments that follow-up had wrapped mid-sentence, so each sentence sits on its own line.
  They are in `internal/battencli/wire.go`, `internal/battenshed/deps.go`, `internal/landingshed/fixerrun.go` and `internal/landingshed/parentalign.go`.
  The wrapped sentence in `contracts/orchrole/role-landing-halts.md` got the same repair.

Gate: `lym gate test` on `internal/landingshed`, `internal/battenshed`, `internal/battencli`, `internal/orchengine` and `contracts/stencils` ran tier0 with 0 failures (2849 passed, 44 skipped).

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, other statements of the escalate-halt recipe list omit jacquard: fixed as proposed.
- fix-consistency, LOW, `role-beams.md` task-run recipe list omits jacquard: fixed as proposed.
- fix-proposal: no findings.
- fix-affected-set, LOW, other statements of the escalate-halt recipe list omit jacquard: fixed as proposed (same as the fix-consistency finding).
- fix-affected-set, LOW, `role-beams.md` task-run recipe list omits jacquard: fixed as proposed (same as the fix-consistency finding).

Remarks the forks made outside their findings, all older than this change and left unchanged:

- Some of these lists also omit other recipes, such as hardener from the overview's escalate-halt list.
- `docs/overview.md:1421` says a pawl run's escalate goes to the arbiter first, while `contracts/specs/landing-fixer-report-spec.md` says it goes to the orch.

## Disputed

## Deferred

## Rulings
