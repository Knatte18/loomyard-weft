# Changed paths pick review depth and gate scope

A hub's `gate.yaml` gains a `risk` mapping that ranks a task's change by the paths it touches.
The level then picks the gate scope and the Code-Review budget, so sensitive paths get the wider gate and deeper review, and other paths the lighter ones.
Before this, the review rounds came from the run profile chosen before the run, and the gate scope from the gate key alone.

## What changes

`gate.risk` holds four keys, all guard keys and all empty by default, so a hub that sets none behaves as before:

- `high_paths` and `low_paths` are glob patterns, matched as `gate.inert_paths` patterns are.
- `high_profile` and `low_profile` each name a run profile.

`gateslot.Config.RiskOf` ranks a change.
It is high when any changed path matches `high_paths`, and low when every changed path matches `low_paths` and none matches `high_paths`.
Any other change, and an empty one, has no level.

**Gate scope** (`internal/gatecli`):

- A high-risk change widens a `--gate` key of scope `own` from the changed packages to `impactset.DeriveTargets`, the packages that depend on them.
- A low-risk change narrows a `--gate` key of scope `diff` to `impactset.DeriveChangedTargets`, the changed packages alone.
- Each widening or narrowing is named on stderr.
- The change is the diff from the merge base with the parent branch to the working tree, untracked files included.
- A worktree with no parent branch, or a diff that cannot be read, keeps the key's own scope; a read failure is logged at Warn.

**Code-Review budget** (`internal/loomcli`, new `riskbudget.go`):

- The level's profile key names a run profile, and the run takes `loom.code.max_bounces` and `loom.code.hard_max_bounces` from that profile's block for its recipe.
- This budget replaces the one the run's own config gives, including its profile's and its run settings'.
- The full wiring, the landing's check of whether Code-Review is off, and `lym loom circling`'s hard cap all read it.
  When the profile sets the hard cap, the way forward that raises it points at that profile.
- The level ranks the task's committed change, from its merge base to HEAD, with a moved file counted under both its old and its new path.
- A standalone run, an unranked change, a level naming no profile, and a profile with no block for the recipe keep the run's own budget.
- An unknown profile, a block under the recipe's former name, a budget value that is no bounce count, and a hard cap below the soft one fail the read, naming the key.
- `runprofile.Profiles.Block` is new, and `Settings` now builds on it.
- `loomengine.ApplyCodeBudget` is new and applies the two budget keys.

## Design decisions

- The level is never stored.
  Each `lym loom step` wires afresh, so a commit that touches a high-risk path sets the budget of the steps that follow it.
- A `lym loom run` process keeps the Code-Review segment budget it wired at its start.
  Only a process that wired Code-Review off pins the landing's check to off, so a later commit cannot start a review it never planned.
  The landing's check of a process that wired Code-Review on re-ranks the change at each call.
- The profile names are checked where a run reads them, not at config load, since they name entries of another module.
- A change that cannot be read never halts a verb: the run keeps its own budget and the log carries a warning.
  The errors listed above still halt it, and so does a `gate.yaml` that fails to load for a reason other than being absent.

## To check by hand

- A low-risk change narrows only `--gate` keys of scope `diff`; a key of scope `own` is never narrowed, and a key of scope `all` is untouched.
  Decide whether that is the intended reach of the low level.
- A profile picked by risk level contributes only `loom.code.max_bounces` and `loom.code.hard_max_bounces`.
  Other keys in the profile's block, such as the Plan-Review budget, are not taken.
  Decide whether that is the intended reach.
- Run `lym gate test` against a hub with `gate.risk` set, once with a change in a `high_paths` file and once with a change inside `low_paths`, and confirm the stderr line and the package set of each.

## Merge danger

**Door:** two-way
**Blast radius:** loom
