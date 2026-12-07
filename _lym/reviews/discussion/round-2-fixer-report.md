---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Of the fix key's two choices, took the second: red-first runs gate.build once on this machine in the worktree when the linked directory (node_modules, or Python's root .venv) is missing, then links. Not the first choice alone (name `--host local` as the way forward), since every fresh worktree of a farm hub would then fail its first red-first check and need a hand-run call; D2 and D17 still name `--host local` as the other route."
  - id: F2
    disposition: fixed-differently
    reason: "Applied the proposed lock guard, and also added `[ ! package.json -nt node_modules/.package-lock.json ]` to it after the self-check showed the lock-only guard skips npm ci on this machine for a package.json out of step with the lock, which the farm's fresh install refuses, so verdicts would differ by placement."
---

# Round 2 fixer-report

## Changes

All in `_lym/discussion/decision-record.md` unless named otherwise.

- F1 (fixed differently):
  - D10: when the worktree root holds no `node_modules`, the check runs `gate.build` once on this machine in the worktree and then links;
    it fails with the build's failure, or with a missing-`node_modules` cause whose way forward is a `gate.build` that installs the lock (D17's doc).
  - D10, Python paragraph: `python-checkout` takes the same rule for the root `.venv`, since the checkout build that `red_first_shared_build: false` stops was its only route to an environment (`linkVirtualEnvironments`, `internal/gatecli/redfirstpython.go:221-223`).
  - D10: the neutral helper's list names the worktree build.
  - D2: the "Locally it makes" sentence now separates a tier on this machine (builds in the worktree) from a farm-placed tier (builds in the farm run's tree, worktree untouched), and names where a farm hub's worktree gets `node_modules`.
  - D17: the `docs/typescript-hub.md` bullet carries that; a new bullet updates `docs/python-hub.md`'s Red-first section.
  - Acceptance: a new D10 criterion for a worktree with no `node_modules` (build makes it, build fails, build makes none) and a Python worktree with no `.venv`.
- F2 (fixed differently):
  - D2: the build is guarded by npm's hidden lock against `package-lock.json` and `package.json`, replacing the reinstall-every-call sentence;
    the hidden-lock fact is stated unverified with its fallback, and the lock-change race is a stated bound.
  - D10 points at D2's bound; D17's bullet and review criterion carry the guarded build and the bound.
  - Constraints: the npm facts bullet adds the hidden lock, uncounted; the D14 criterion pins it and that a second build keeps `node_modules`.
- `_lym/discussion/support-log.md`: a Round 2 entry records both choices.

No test was added or changed: the target is a decision record, so no red-check applies.

## Self-check

- fix-consistency, LOW, D10's "makes that doc's claim true" overstated after the Python worktree build: fixed (now "in the checkout").
- fix-consistency, LOW, D17 bullet lacked the false red-first half of D2's bound: fixed.
- fix-consistency, LOW, D10's neutral-helper list lacked the worktree build: fixed.
- fix-claims, LOW, D2's sources of a farm hub's `node_modules` omitted the local rerun: fixed.
- fix-claims, LOW, D10's "gives a Python worktree an environment" misstated where the build runs: fixed.
- fix-claims, LOW, D2's bound said "reads red" where D10 step 3 may read unjudged: fixed ("can read red").
- fix-proposal, MEDIUM, the lock-only guard skips `npm ci` for a `package.json` out of step with the lock: fixed (guard reads `package.json` too, D2, D17, D14 criterion, support log).
- fix-way-forward, LOW, the D10 criterion asked for farm placement the checkout never observes: fixed ("as a fresh worktree of a farm hub has").

## Disputed

None.

## Deferred

None.

## Rulings

None.
