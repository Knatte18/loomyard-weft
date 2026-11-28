---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed batten wording, that a task worktree's bootstrap verb now starts a jacquard child, puts the change on the wrong component: the verb already served jacquard (the childRecipeSupported doc comment in internal/battencli/wire.go), and the diff changes batten's admission list and refusal text. The rest of the proposed blast radius is written as proposed, and the door stays two-way."
---

# Fixer report, code round 1

## Changes

- **F1** (commit `3e87b7ffa`), `contracts/specs/raddle-proposal-spec.md`: the example's `cells` entry and the part's `cost_line` name the jacquard cell,
  and a sentence under the `cells` bullet says a tapestry part's cost rests on that cell.
  Raddle-File sets `Discussed` on the entries it files (`internal/boardengine/raddlefile.go:197`).
- **F2** (commit `e922ddac1`): `tools/tokencount/tokencount.sh` and `tools/tokencount/tokencount.cmd` name jacquard in the default selection.
  The same stale wording in a comment of `tools/tokencount/count_test.go` is corrected in the same commit.
  `lym gate test ./tools/tokencount` passed.
- **F3**, fixed differently, `_lym/landing/summary.md`: the blast radius names batten, the loom arbiter's recipe description, `lym report` and tools/tokencount.
  The batten part reads "admits jacquard as a child recipe, so Run-Shed starts it in the task worktree, and names it in the refusal",
  in place of the proposed bootstrap-verb wording.
  The file lies under `_lym`, so it has no commit.
- **Beyond the findings** (commit `6a0fc8277`), `docs/overview.md`: the report entry said convergence and timing cover tapestry and darn runs.
  It now names tapestry, jacquard, darn and hardener, as `runRecipes` in `internal/reportengine/runs.go` does.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal, LOW (F3's batten wording names the wrong component): fixed as proposed; the F3 entry above is the result.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
