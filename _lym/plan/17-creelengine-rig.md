# Card 17 — creelengine-rig

**Create:**
- `internal/creelengine/rig_test.go`

**Move:**
- `internal/creelengine_test#newEnv`
- `internal/creelengine_test#env`
- `internal/creelengine_test#env.withHubs`
- `internal/creelengine_test#env.withBridge`
- `internal/creelengine_test#env.withJournal`
- `internal/creelengine_test#newRig`
- `internal/creelengine_test#rig`
- `internal/creelengine_test#rig.options`
- `internal/creelengine_test#rig.optionsOn`
- `internal/creelengine_test#rig.start`
- `internal/creelengine_test#rig.spawn`
- `internal/creelengine_test#rig.client`
- `internal/creelengine_test#rig.writeJournal`
- `internal/creelengine_test#rig.rawExchange`
- `internal/creelengine_test#newFlaggedEnv`
- `internal/creelengine_test#newHubPair`

**Intent:** D4's one shared rig for `internal/creelengine`'s external test package, which the store and daemon builders share.
`internal/creelengine/rig_test.go`, package `creelengine_test`, untagged: it holds support only, no test.
Move into it, unchanged in behaviour, the store builder `newEnv` with its `env` type and the setup methods `withHubs`, `withBridge` and `withJournal` from `verbs_test.go`,
the socket daemon builder `newRig` with its `rig` type and every method of it from `server_test.go`, `newFlaggedEnv` from `flags_test.go` and `newHubPair` from `crosshub_test.go`.
`newFlaggedEnv` and `newHubPair` become options or methods over `env` where they only add to its setup, so one store builder remains; the daemon rig builds its store through the same path.
The `env` methods that drive one family's cases, such as the scheduler steps `deliver_test.go` adds or `post` and `readBodies` in `verbs_test.go`, stay in the files of the tests that call them, since Go keeps a type's methods in any file of its package.
The rig builds no hub or repository: these builders use `t.TempDir`, `lymtemp` and the standing `creelfake` delivery and clock, as today, and no new stand-in or answer content joins them.
Every test keeps passing unchanged; no test is deleted here, and no production code changes.
