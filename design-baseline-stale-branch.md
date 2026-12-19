# Judge a branch that predates a baseline cut against its own base, or merge the parent first

`baseline-stale-branch` · Task · bug, gate · running · Code-Burler-Review

When a landing lowers a package's cost baseline (for example c1deec93e for battencli, 7e73f8e3d for several packages), a run whose branch predates that landing still runs the old, costlier tests, and its verify gate stops at Code-Burler-Fix with "rose past its cost baseline" for packages the run never touched.
It happened twice on 2026-12-19 (dobby-pass-wave-followup-0ae4d0, dobby-pass-gate-remaining-calls); both passed after merging main into the branch by hand.

## Change

Before the cost-baseline check fails a package, `internal/gatecli/ratchet.go` should check whether the branch lacks the parent commit that set that baseline.
If it does, either merge the parent branch and re-run, or judge the package against the baseline the merge base held, and name that in the gate line.
The hand-back's way forward should name the merge, not cutting tests or raising the baseline.
