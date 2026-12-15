---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

## Changes

- **F1**: `docs/research/arras-second-plan-review-worth.md` preamble is `status: acted-on` with a one-line outcome; the `docs/research/README.md` entry carries the same outcome.
- **F2**: deleted the `docs`, `research` and `driver` profile lines from `contracts/stencils/raddle/raddle-template-agent.md`.
- **F3**: `_lym/landing/summary.md` now reads `**Door:** one-way` and `**Blast radius:** hub`; `lym loom validate-description` answers `ok: true`.
  The file is outside git, so no commit holds it.
- **F4**: `profileRunSettings` in `internal/orchcli/rolerequests.go` passes the discussed flag to `TaskProfile` only when `loomrecipe.DiscussionApprovalRow` reports the recipe has no Discussion of its own.
  `orchcli` already sits beside other `*cli` packages that import `loomrecipe`, and the package compiled and passed the guards.
  Added two rows to `TestReleasedRunSettings_TurnARequestOnOnlyForAReleasedTaskOfTheOrchsBeam`: a running discussed motif task keeps its seeded default, and a discussed arras task takes light.
  Red-check: with the line `discussed = !hasOwnDiscussion` changed to `discussed = !hasOwnDiscussion || true`,
  `RunningDiscussedMotifTaskKeepsItsSeededDefault` failed (`releasedRunTurnsOn(loom.code.review_ask_parent) = false; want true`) under `lym gate test --tier 0 ./internal/orchcli`; the line was restored and `git diff` was empty.
  The arras row passes either way: it pins resolution that already held, and was not red-checked.
- **F5**: the discussed-task rule is stated in `internal/runprofile/doc.go`, `internal/runprofile/template.yaml`, `internal/battenshed/deps.go` (both sites), `internal/fabriccli/roleguard.go`, `internal/boardengine/render.go` and `docs/overview.md`.
  The self-check found one more site, `internal/boardcli/cli.go`, fixed in its own commit.
- **F6**: `internal/loomcli/doc.go` names the re-run as motif.

Every changed Go package passed `lym gate test --guards`; `lym loom lint-comments` is clean.

## Self-check

- fix-code-correctness, LOW, a discussed task with a non-embedded recipe would make `releasedRunSettings` fail: disputed, premise false.
  The board restricts a task's recipe to the embedded recipe names (`internal/boardengine/task.go:448`, `internal/loomrecipe/names.go:225`), so `DiscussionApprovalRow` cannot refuse one a task holds.
- fix-code-consistency, LOW, `internal/boardcli/cli.go:491` still states the old rule: fixed.
- fix-proposal: no findings.

## Disputed

- Self-check finding, fix-code-correctness LOW. Ground: `premise false`.
  The board's recipe set is closed and equals the embedded recipe names, so the new error path is unreachable for a board task.
  Evidence: `internal/boardengine/task.go:448`, `internal/loomrecipe/names.go:225`.

## Deferred

None.

## Rulings

None.
