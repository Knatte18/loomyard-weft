---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- F1 (`8e64b001f`): `dropForkedAccounts` runs `configengine.Unset` only when a key is forked.
  While the pair is unmarked, it then commits the worktree `beam.yaml` whenever `fabricengine.AnchoredPathHasContent` matches it.
  The doc comment states the retry.
- F3 (`c077583fb`): fixed by the first choice of the `fix` key.
  The fact it left unverified holds: `PullRequestDeps.BeamRecord` is non-nil on a beam's run only (`internal/landingshed/deps.go`, wired in `landingDeps` for the pawl recipe).
  `configChangeNotice` leaves out the two account keys only then, and `beam.autonomy` always.
  The `worktreeOwnBeamKeys` variable is gone.
  `TestFinalize_ConfigChangeNotice` marks its row for the beam's own keys as a beam's landing and adds the task's-landing row.
  Red-checked both ways at tier 0:
  with the skip unconditional, the task row failed (`notices = []; want exactly one`);
  with the skip removed, the beam row failed (a notice naming `beam.account` and `beam.task_account` was queued).
- Self-check fixes:
  `92fc5dc76` states in the `configChangeNotice` comment why a beam's notice also leaves out an account key set later,
  and `7f3e9023c` rewrites that comment as one sentence per line, each under the length limit.
  `5a928ed77` rewords the commit subject of `dropForkedAccounts`, which now claims no removal.
  `e35101b76` extends `TestPawlDeps_MarkBeamDropsTheAccountsTheBeamForkedWith` with a pair whose removal is uncommitted.
  Red-checked at tier 1: with the early return on no forked key restored, it failed (`records status = "M _lym/config/beam.yaml" after the mark of c`).
- The change description (`_lym/landing/summary.md`, not committed here) states the retried commit, the beam-only skip and the test rows.
  `lym loom validate-description` passes.
- Gate: tiers 0 and 1 over `./internal/loomcli` and `./internal/landingshed` passed on the final code.

## Self-check

- fix-consistency 1, LOW, the notice comment and the description give a reason for an absent key only: fixed.
- fix-code-correctness 1, LOW, no test catches the F1 defect: fixed, as a coverage gap.
- fix-code-correctness 2, LOW, the commit subject can describe a drop that did not happen: fixed.
- fix-proposal 1, LOW, the same subject defect: fixed, merged with fix-code-correctness 2.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
