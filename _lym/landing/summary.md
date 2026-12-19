# Hold an in-process pass's network calls under a pause

A pass the dobby runs on a goroutine of its own now carries a network gate on its context.
A pause holds that pass's git and GitHub calls under its run's slug and marks them in flight, as it does for a run's own process.

Before this change a hub-wide pause, a run's pause, an adopt's Bolt hold and a hibernate refused a new pass, but a running pass's own calls went on.
The dobby starts in the hub root, so it installs no network gate, and the pass had no way to name its slug to `pauserecord`.
None of its calls was held, and none was marked in flight, so a pause's grace never waited for them.

## What changes

- `pauserecord.WithGate` carries a `Gate` on a context.
  `NetworkContext` and `AdmitContext` read that gate ahead of the process's installed gate.
  The call waits under the carried gate's slug and is marked in flight there with the host's pid.
  A wait at a carried gate ends when the context it was carried on ends, and the call fails with that context's error, so a cancel of the pass frees it.
  `Network` and `Admit` keep their process-wide behaviour.
- `gitexec` gains `RunGitContext`, `RunContext` and `RunWithinContext`.
  A remote command waits at the gate its context carries, and one whose wait the gate's context ends runs no git.
- `gitrepo.NewContext` returns a handle whose remote calls, and the pause admissions its remote-refs and push round locks take, go through the gate on its context.
- `fabricengine`: `SyncOptions.Context` reaches the admissions of `Bolt.Pull` and `PushPairAnchored`, and `FetchPairTips` and `FetchRecords` take a context.
  `pairteardown.RunPush.Context` carries it into `PushRun` and `HandOverOwnedElsewhere`.
- `githubclient`'s transport reads the gate on the request's context.
- `tendercli.PassGate` builds a pass's gate over the prime location.
  `battencli` carries it on an in-process pass's context once the pass is wired, and the pass's catch-up and verdict fetches go out under it: the Bolt pull, the run's fetches, its owed pushes and a hand-over.
- `battencli.HubCatchUp` takes the context its calls go out under.
  The dobby's own catch-up and the adopt's pass one that carries no gate, so the dobby's loop stays ungated.
  That loop must reach origin under a hibernate's own pause, which only a step after the catch-up lifts.
- `docs/overview.md` and the package docs of `pauserecord`, `gitexec`, `gitrepo` and `tendercli` describe the carried gate.

## Design decisions

- An admission belongs to the gate it was taken on.
  One taken under a carried gate passes only the calls under that gate, and the process's admissions pass none of them.
  Otherwise one pass's lock holder, or the dobby's own Bolt pull, would let every other pass's calls through a pause.
- The fabric verbs and `RunPush` take the context as an options field rather than a new parameter.
  Their many other callers keep their signatures and carry no gate.
- The fabric verbs need the context only at their entry admission.
  Every call under that admission passes at once, and the admission's marker covers the verb's calls in flight.

## Not covered

A few network calls a pass makes on its own goroutine still carry no context.
A pause neither holds nor marks them: the driver's board sync, the hand-back records push, the owner pre-flight's pull, the machine registration in the catch-up, and the board pull and owner claim before the pass is wired.
They are filed as a follow-up.

## To check by hand

- No test drives a whole in-process pass under a pause.
  The tests pin the carried gate in `pauserecord`, and a remote git call through it in `gitexec`.
  Check by hand on a dobby with a run in flight: pause the run with `lym tender pause <slug>` while its pass catches up.
  The pass's fetch should wait and show a held line in the dobby's log, and should show in flight under the run's slug until the resume.

## Merge danger

**Door:** two-way
**Blast radius:** pause
