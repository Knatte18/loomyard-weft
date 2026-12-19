# Hold an in-process pass's network calls under a pause

A pass the dobby runs on a goroutine of its own now carries a network gate on its context.
A pause holds the pass's Bolt pull, run fetches, owed pushes, hand-over and verdict fetches under its run's slug,
and marks them in flight, as it does for a run's own process.
The pass's other network calls stay unheld, listed under `## Not covered`.
A continue pass runs no catch-up and no verdict fetch, so the gate holds none of the calls named above for it.

Before this change a hub-wide pause, a run's pause, an adopt's Bolt hold and a hibernate refused a new pass,
but a running pass's own calls went on.
The dobby starts in the hub root, so it installs no network gate, and the pass had no way to name its slug to `pauserecord`.
None of its calls was held, and none was marked in flight, so a pause's grace never waited for them.

## What changes

- `pauserecord.WithGate` carries a `Gate` on a context.
  `NetworkContext` and `AdmitContext` read that gate ahead of the process's installed gate.
  The call waits under the carried gate's slug and is marked in flight there with the host's pid.
  A wait at a carried gate ends when the context it was carried on ends, and the call fails with that context's error,
  so a cancel of the pass frees it.
  `Admit` keeps its process-wide behaviour, and `Network` is replaced by `NetworkContext`.
- `gitexec` gains `RunGitContext` and `RunContext`, and `RunWithinContext` replaces `RunWithin`.
  A remote command waits at the gate its context carries, and one whose wait that context ends runs no git.
  The probe of a host with a standing wait passes the same gate.
  `hostwait.Gate.Cancelled` lets a cancel of the call's context end a standing host wait before its next sleep.
- `gitrepo.NewContext` returns a handle whose remote calls, and the pause admissions its remote-refs and push round
  locks take, go through the gate on its context.
- `fabricengine`: `SyncOptions.Context` reaches the admissions of `Bolt.Pull` and `PushPairAnchored`,
  and `FetchPairTips`, `FetchRecords` and `OriginBattenStatus` take a context.
  `HandOverRequest.Context` reaches the remote calls of `HandOverTips` and the admission it now takes
  before the teardown lock.
  `pairteardown.RunPush.Context` carries it into `PushRun`, `HandOver` and `HandOverOwnedElsewhere`.
- `githubclient`'s transport reads the gate on the request's context,
  and closes the request body when it sends nothing.
- `tendercli.PassGate` builds a pass's gate over the prime location.
  `battencli` carries it on an in-process pass's context once the pass is wired.
  The pass's Bolt pull, run fetches, owed pushes, hand-over and verdict fetches go out under it.
- `battencli.HubCatchUp` takes the context its calls go out under.
  The dobby's own catch-up and an adopt's catch-up pass one that carries no gate, so the dobby's loop stays ungated.
  That loop must reach origin under a hibernate's own pause, which only a step after the catch-up lifts.
- A fetch that a cancel ended is returned as it is, without the probe of origin that tells why a fetch failed.
- `docs/overview.md`, the `gitrepo` client boundary pattern and the package docs of `pauserecord`, `gitexec`,
  `gitrepo` and `tendercli` describe the carried gate.

## Design decisions

- An admission belongs to the gate it was taken on.
  One taken under a carried gate passes only the calls under that gate, and the process's admissions pass none of them.
  Otherwise one pass's lock holder, or the dobby's own Bolt pull, would let every other pass's calls through a pause.
- The fabric verbs and `RunPush` take the context as an options field, so their other callers keep their signatures
  and carry no gate.
  `FetchPairTips`, `FetchRecords` and `OriginBattenStatus` have no options struct and take it as a parameter.
- A verb that takes an admission is held at its entry, before the lock it takes.
  Every call under that admission passes at once, and the admission's marker covers the verb's calls in flight.

## Not covered

The pass gate is narrower than every network call of a pass, and this is accepted as a gap.
A pause neither holds nor marks these calls of an in-process pass:

- the driver's board sync and the hand-back records push;
- the owner pre-flight's pull and the machine registration in the catch-up;
- the board pull and owner claim before the pass is wired;
- the Land row's pull, which `Fabric.Pull` admits at the process's gate;
- the default-branch fetch of a review's pair;
- the bench pairs' archive pushes at teardown;
- the run's origin reconcile when a full pass resumes it, likely the most frequent of these;
- the `Run-Shed` row's owner check, another origin reconcile;
- the origin reconcile of a run whose pair is gone;
- the pair-create row's read of a beam member's task branch on origin;
- any GitHub call, since no pass call to GitHub is given the gate's context.

## To check by hand

- Check that the narrowed gate under `## Not covered` is acceptable for the pauses you rely on,
  `internal/battencli/inprocess.go` at `gateNetworkCalls`.
- Check that a hand-over's read of origin, owed tip push and archive tag pushes go through the pass's gate:
  `HandOver` in `internal/pairteardown/handover.go` and `runHandOver` in `internal/fabricengine/handover.go`.
  No test fails if `reader.network = ctx` alone is removed from `runHandOver`,
  and none checks that the admission comes before the teardown lock.
- `TestTierPurity_UntaggedTestsSpawnNothing` in `cmd/lym` was not run, though the change edits the token list it reads.
  Run it by name.
- No test covers the gate on the verdict fetch that `armAt` wires through `hubRunVerdict`.
  In that fetch, a cancel during the second, code-ref fetch still reads as an unreachable origin.
- No test drives a whole in-process pass under a live pause.
  On a dobby with a run in flight, pause the run with `lym tender pause <slug>` while its pass catches up.
  The pass's fetch should show a held line in the dobby's log and a waiting marker under the run's slug.
  It is marked in flight only once the resume lets it go.

## Merge danger

**Door:** two-way
**Blast radius:** gitexec
