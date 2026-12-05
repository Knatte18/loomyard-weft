---
verdict: CIRCLING
rationale: "F20 (MEDIUM, design) maps to uv-venv-facts-unpinned, open in rounds 1, 2 and 3: the fact that a uv-managed CPython runs after being copied is still deferred, and the writer can neither observe it nor take either offered choice without the run's parent"
---

The latest round carries one finding, F20, and no BLOCKING one.
It carries F19 on the key `uv-venv-facts-unpinned`, which the facts list as open in rounds 1 and 2, so `CONVERGED` is not available.

The rest of the loop progressed.
F16, F17 and F18 are resolved, and two of the facts under this key are now pinned by cited documentation.
The part that remains has not moved: the relocatability of a uv-managed CPython is still an `## Open risks` bullet.
The review states that no uv document pins it and that `shuttle.deny_python` refuses the observation in the writer's session.
Another fix round cannot close it on its own.

The parent has two choices, both from F20:

- Accept the gap: keep the bullet and state in D6's Bound what a failure costs.
  The writer must first read how the gate judges a failing build command on the farm, which the review marks as unverified.
- Close the gap: the hub orch or the operator, working from the prime worktree, sets `shuttle.deny_python` to false for one observation.
  They copy a uv-managed CPython install and a `.venv` made from it into another directory and run the copied `bin/python` there.
  The writer records the command, its output, the uv version and the date in Constraints, and drops the bullet.

Under either choice the tier1 farm acceptance row stays.

The review has no `## Focus departures` section.
I departed from no finding's class or severity, and F20 cites no PATTERN entry.
