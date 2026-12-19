# Run the release gate locally while farms lack only the release it signs

Under `beam.gate_host: farm`, a deploy that changed the build could not finish.
A farm on an older `lym` build takes no runs until a newer signed release reaches it,
and the deploy signs that release only after its release gate passes.
`tools/deploy` calls that gate with no host, so the call waited on the farm and failed.

A farm-host call of the release gate key now counts this machine as a candidate,
but only while every listed peer refuses it solely for lack of a release of this machine's own `lym`.
The signed release then reaches the peers through the listeners the deploy restarts.
No other call gains a way to run on this machine,
and the release gate waits for a peer or fails as before when any peer is down for another cause.

## Design

- The farm listener decides whether the release is the one thing a farm lacks, and records it as `awaits_own_release`.
  It does so only for a production `lym` on a machine that signs releases and holds no release of that build.
  A farm with a key-pin or refused-release cause is not marked, and a farm that is also down for another reason does not count.
- `lym gate farm replace-listener` now also replaces a listener that records such a farm, even on the installed build.
  A listener offers a farm the held release only when the farm connects, so this is what gets the new release to it.
  A listener with an active run is left as it is, and its farm is offered the release at its next connection.

## To check by hand

The fix has not been exercised by a real deploy.
On the first production deploy under `gate_host: farm` with a farm on an older build, check three things:

- the release gate runs on the deploying machine;
- the release is signed;
- the farm installs it and takes runs again.

## Merge danger

**Door:** two-way
**Blast radius:** gate
