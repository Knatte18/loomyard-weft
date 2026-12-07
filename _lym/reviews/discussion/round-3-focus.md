---
round: 3
focus:
  - "Worktree environment on a farm-enabled hub (decision-record.md D2, D10, D17 and the D10 acceptance criterion): a farm-placed tier sends gate.build to the farm (farmBuild in internal/gatecli/farmroute.go) while red-first runs in a local checkout. Settle where the worktree's node_modules comes from, whether every stated way forward produces it on this machine, and what a Python worktree with no .venv gets when red_first_shared_build is false (linkVirtualEnvironments in internal/gatecli/redfirstpython.go skips a missing .venv)."
  - "Install against concurrent use (D2, D10, D17): gate calls of one worktree with different words run as separate runs, and npm ci removes node_modules before reinstalling. Settle whether the documented build can remove or change node_modules while another run's vitest tier or a red-first checkout link reads it, what bound is stated, whether any npm behaviour the rule rests on is pinned, and whether a load failure from a missing package can read as a red-first red."
---
