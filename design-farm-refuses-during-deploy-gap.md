# Farm gate calls are refused while a landing's release is on its way to the farm

`farm-refuses-during-deploy-gap` · Task · bug, gate, farm, deploy · draft

Depends on: [`test-cut-gate-report`](design-test-cut-gate-report.md), [`farm-gate-drops-update-files`](design-farm-gate-drops-update-files.md), [`wait-process-live-after-figures`](design-wait-process-live-after-figures.md)

## Seen

Each landing deploys a new lym build on the hub at once, while the release reaches septim a few minutes later.
In that gap every farm-hosted gate call of a running run is refused with "the farm on septim takes no run of this hub: the farm runs lym build X and this hub's is build Y, and this machine holds no verified release".
The refusal reaches the weaver as a failed card or verify gate with no failing test; it holds and asks the orch, and the run stalls until someone tells it to rerun.
On 2026-12-19 this hit test-cut-loom-plan and test-cut-gate-report twice in ten minutes, after e22526669 and 2cf93d863 landed.

## Idea

When the only mismatch is a release the deploy is carrying to the farm, the gate call waits for that release to arrive and then runs, instead of refusing.
It refuses only when no deploy is in flight, or the wait passes a bound, naming the stuck deploy.
efe698cce did the same for the release gate itself; this widens it to every farm-hosted call.
