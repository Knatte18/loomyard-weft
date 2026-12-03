The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/beamcli/doc.go:265: wrapped break: // Every dobby's `Deps.RecordEvents` appends its events to the hub's event record through `boardengine.RecordEvents`,
internal/configcli/doc.go:91: wrapped break: // A `--set`, `--unset` or editor save that succeeds on any layer records one hub event per changed key
internal/configcli/events.go:28: wrapped break: // record reads the layer file at path as it stands after a successful write and records one event per key that
internal/hubevents/configchange.go:11: wrapped break: // ConfigChangeDrafts returns one config-change event per key whose value differs between before and after,
internal/hubreconcile/doc.go:109: line length: // The board's files are of the default layer, a worktree's of the worktree layer and its local override files of the local layer.
internal/hubreconcile/doc.go:110: line length: // The events are recorded once the step's write has landed, since the board's write lock is held for the whole hub-wide write;
internal/hubreconcile/events.go:73: wrapped break: // recordConfigChanges records in the hub's event record at boardDir each key of the module files under anchor
internal/loomcli/hubevents_integration_test.go:2: line length: // It covers a board write, a config change and a stop-settling decision call, and that a run's own status write records none.
internal/loomcli/hubevents_integration_test.go:48: wrapped break: // TestHubEvents_WritingVerbsRecordOneEventEach runs the built lym's board upsert, config set and decision add verbs
internal/sheddriver/settle.go:68: wrapped break: // SettlementText words a settle record as one sentence for a hub event,
internal/tendercli/doc.go:44: wrapped break: // A hold and the `resume <slug>` that lifts one each record an event in the hub's event record,
