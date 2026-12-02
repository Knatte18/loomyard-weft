---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Fixer-report, round 1

F2 is a `decision`-class finding held by the parent; it is neither fixed nor reported here.

## Changes

- F1, commit `6354ff2d2`: `claudeFileCandidates` in `internal/shuttleengine/codexengine/manifest.go` emits the working directory's `CLAUDE.md` as `DeliveryOmitted` with a reason when a heddle-rendered `AGENTS.override.md` sits beside it, and its doc comment says so.
  `TestPrepare_WritesTheManifest` expects the omitted item in `AutonomousSpecWithSkills`.
  The verdict assertion now expects `CLAUDE.md` ahead of the omitted hooks in every row but the two `unmarked` rows, which hold no rendered override.
  Red-check: with the new branch disabled by `false &&`, `TestPrepare_WritesTheManifest/AutonomousSpecWithSkills` failed on the delivery assertion (`native`, want `omitted`) and on the verdict assertion; the break was restored and `git diff` held only the intended changes.
  Gate: `lym gate test ./internal/shuttleengine/codexengine ./internal/shuttleparity` passed with 0 failed.
- F3: `_lym/landing/summary.md` now reads `**Blast radius:** codex`; `lym loom validate-description` accepts it.
  Not committed, since the file sits under `_lym`.
- Self-check LOW: `_lym/landing/summary.md` gained a Changes bullet and a Tests bullet for the manifest change.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: LOW, the summary under-reported the manifest change; fixed as proposed in `_lym/landing/summary.md`.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
