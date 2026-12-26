```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fix carried out (fix-proposal lens).

Cases tried that held up: F1, F3, F4, F5, F6, F7 and F9.

**MEDIUM: F2, `ensurePackages` / `ownBuildsLackingPackages` (`internal/gatecli/redfirstcheckout.go`)**
The new step also builds for tiers that will run nothing, so a check that judged correctly before can now exit 1.
- **Case:** the key holds vitest tiers `a` and `b`, each with its own build. Only `a/node_modules` exists, and the diff changes a test file under `a` only.
- **Before:** `holdsPackages` found `a`, no build ran, `b` was skipped because `filesUnderTierDir` gave it no targets, and `a` judged the test.
- **Now:** `b`'s own build runs first. If it is slow, the check pays for it. If it fails, `buildInWorktree` refuses the whole check.
- **Evidence:** `run` calls `ensurePackages` with every fitting tier, and only the later loop drops a tier with `len(targets) == 0`. `ownBuildsLackingPackages` never asks for targets.
- **Possible change:** in the partial case, skip a tier for which `language.targets(tier, …)` is empty. Both kinds compute emptiness without needing a real checkout path: TypeScript ignores it, and Python's targets are never empty.

**LOW: F8, `docs/gate-farm.md`, the `shared_build` farm paragraph**
The proposed wording leaves out the first run of a second, distinct step.
- **Text:** "The call's first such run there with a build step runs that step first, and ... later runs there with the same step skip it".
- **Case:** tier0 uses step A and tier1 uses step B. Tier1's run is not the call's first run with a build step, so the sentence does not say that it builds B. `farmBuildKey` keys each step separately, so it does build B.
- **Possible change:** "The first run there with each build step runs that step first".

Tool calls: none.
