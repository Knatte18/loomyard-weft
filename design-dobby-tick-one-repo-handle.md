# Dobby tick: one repository handle per listing, profiled

`dobby-tick-one-repo-handle` · Note · enhancement, dobby, fabric

Depends on: [`dobby-tick-judges-all-runs`](design-dobby-tick-judges-all-runs.md)

## Seen (2026-12-01)

`dobby-tick-judges-all-runs` narrowed dobby's tick to re-read only the runs that changed, but left two of its record's Goal points unbuilt, deferred at Code-Review:
one repository handle per tick, since `gitrepo.New` still runs per fabric read of a run listing;
and a profile before and after the narrowed tick.

## Idea

Measure one run listing on a hub before and after, as `docs/research/hub-services-cpu-profile.md` did (CPU-seconds and git process count).
If git handle setup still shows, open one repository handle per listing in `NewRunListing` and pass it to the fabric reads the run reader makes (`taskBranchOnOrigin`, `childOnOrigin`, `parkedOnOrigin`, `codeTip`, `originParentHolds`, `localParentHolds`), changing those `fabricengine` signatures where they take no handle today.
