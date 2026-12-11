# Tell the orch when the hub's tenter policy changes

A pull that brings a change to the hub's `_tenter/` policy into the Bolt checkout was seen only
when the next launch or restart refused at its tenter check start (`Runner.checkTenterStart`),
with `tenter approve` as the way forward.
Nothing told the orch before that, and running sessions keep the policy approved at their start.

The prime's dobby now watches the policy.
While `shuttle.tenting` is on, it reads a digest of the Bolt checkout's `_tenter/` at most once a minute.
When the digest differs from the one it last recorded, it posts a `[tenter]` line to the orch and records the new digest.
The line names the change and the `tenter approve` line to run from the operator's own terminal.
Each change is posted once.

The change also pins with a test that `fabricengine.SpawnDetachedPush` forks no pusher inside a tent.
The check itself was already in place.
The new `internal/fabricengine/spawn_test.go` sets `tenting.InsideEnv` and asserts that a push request inside a tent returns nil,
while the same request outside one reaches the fork, which a test binary refuses with `ErrSpawnUnderTest`.

## Design decisions

- **One watch in the dobby tick, not a result from every pull.**
  `fabricengine.Pull` and `PullThenCommitWritten` get no changed-paths result, and no pull caller gets a notice seam.
  A single content check sees a change whichever pull brought it, board writes included,
  without threading a result through every caller or crossing the fabric and orch routing boundaries.
- **`tenting.PolicyFingerprint`** is a SHA-256 over every file under the config directory at any depth.
  Each file is framed by its slash path and length, so an added, removed, renamed or edited file changes the digest.
  A missing directory reads as an empty one.
  A link to the config directory is followed and a link to a file is read as that file;
  a link to a directory inside the policy fails the read with a way forward.
  `tenting.ConfigDirOf` now names the config directory for both `ForAgent` and the watch.
- **The digest lives in the dobby state record** as `tenter_policy.fingerprint` (`State.TenterPolicy`), so a restarted dobby keeps its baseline.
- **The first read records silently.**
  With nothing to compare against, it posts nothing.
  A change made before a machine's first read therefore shows only at the next launch's or restart's refusal.
  The doc comment of `watchTenterPolicy` and the watch section of `internal/dobbyengine/doc.go` say so.
- **A failed post records nothing**, so the next read posts again; a failed read is logged through its own failure episode in the tick.
- **Tenting off watches nothing.**
  `hubTenterPolicy` in `internal/beamcli/dobbyprime.go` reads the switch at each read and answers no digest while it is off;
  the recorded digest stays as it was.
  Turning tenting back on after the policy changed therefore posts the line at the first read.
- The prime alone is wired, in `hubDobbyDepsStarting`; other dobbies leave `Deps.TenterPolicy.Fingerprint` nil.

`docs/overview.md`, `internal/beamcli/doc.go` and `internal/dobbyengine/doc.go` describe the watch.

## Check by hand

- `hubTenterPolicy`, the wiring that loads the shuttle config and builds the change line, has no test.
  On a hub with `shuttle.tenting` on, edit a file under the Bolt checkout's `_tenter/`.
  Confirm the orch gets one `[tenter]` line within about a minute, and no second one on later ticks.
- Confirm that the change line reads correctly with real paths.
  `hubTenterPolicy` assembles it from `tenting.Program`, the config directory and `Confinement.ApproveLine()`.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
