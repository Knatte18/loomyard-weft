# The prime dobby reports a tenter policy change a pull brought in

A Bolt pull that brings in a change to the hub's `_tenter/` policy used to go unnoticed until the next launch or restart.
There, the tenter check start refused and stopped, with `tenter approve` as the way forward.
Sessions already running keep the policy approved at their start, so nothing told the operator an approval was due.

## What changes

- `tenting.PolicyFingerprint` returns a SHA-256 digest of a config directory's content: every file at any depth, framed by its path and length.
  A missing directory reads as an empty one.
  `tenting.ConfigDirOf` names the hub's config directory under a Bolt checkout, and `ForAgent` now uses it.
- The prime's dobby gets a new step that watches the tenter policy (`internal/dobbyengine/tenterpolicy.go`).
  It reads the digest at most once a minute through `Deps.TenterPolicy.Fingerprint`.
  When the digest differs from the one `State.TenterPolicy` holds, the dobby posts the change line through `Deps.Notice` and then records the new digest.
  The first read only records its digest, since there is nothing yet to compare it with.
  A failed post records nothing, so the next read posts again.
- `beamcli.hubTenterPolicy` wires this for the prime's dobby only.
  It reads the shuttle tenting switch at each read and watches nothing while the switch is off.
  Its line names the policy directory and the `TENTER_CONFIG_DIR=<dir> tenter approve` command, to be run outside tenter.
- `TestSpawnDetachedPush_StartsNoPusherInsideATent` pins that `SpawnDetachedPush` forks no pusher inside a tent.
  Outside a tent, the same request reaches the fork.

## Design decisions

- The check runs in one place, the prime dobby's tick, rather than in every caller of a Bolt pull.
  Reading the content of `_tenter/` catches a change whichever pull brought it in, board writes included.
  It needs no changed-paths result on fabric's pull paths and no notice hook in the board engine, `hubreconcile` or `fabriccli`.
  Those packages sit below the notice-posting code in the import graph, or inside the fabric boundary.
- The digest last seen lives in the dobby's machine-local state record under `.lym/beam/`.
  Approval with `tenter approve` is per machine, so each machine's prime dobby reports each change once.
- The no-pusher-inside-a-tent check in `SpawnDetachedPush` already existed in the code.
  This change adds only its test.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
