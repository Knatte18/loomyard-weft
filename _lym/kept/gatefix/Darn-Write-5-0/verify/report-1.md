The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/reedcli/smoke_selvage_keepalive_test.go:57: wrapped break: // SurvivesAndStaysSoleAcrossUpAddRemoveAndReconcile pins Selvage's keepalive and placement guarantees
internal/reedcli/smoke_selvage_keepalive_test.go:60: wrapped break: // Every strand lands in a window of its own,
internal/reedengine/attach_test.go:216: wrapped break: // They also include the status interval and the unset of the two Slack toggle pins, the RC pin,
internal/reedengine/bar.go:15: line length: // Line 3 is the follow button, then the slack toggle, the RC button, the away toggle and the autonomy toggle, then the action row.
internal/reedengine/bar.go:201: line length: // autonomyStateCommandOption is the server-global user option holding the shell line the autonomy toggle's state job runs.
internal/reedengine/bar.go:212: line length: // autonomyFullCondition and autonomyOnCondition are true while the state line holds AutonomyToggleFull and AutonomyToggleOn.
internal/reedengine/bar.go:252: line length: // It holds the follow button, the slack toggle, the RC button, the away toggle and the autonomy toggle, then the action row.
internal/reedengine/bindings_integration_test.go:57: line length: // The bar's state jobs also run this script, as `slack bar`, `beam autonomy-bar` and `fabric sync-status`, at every redraw.
internal/reedengine/follow_test.go:1: wrapped break: // follow_test.go pins the told-geometry follow jump: the window each shape of session listing selects,
internal/reedengine/generation_integration_test.go:24: wrapped break: // TestAdoptPaneGenerationLocked_ReadsTheStampsOfRealSessions guards adoption of a recorded pane generation
internal/reedengine/namerepair_test.go:1: wrapped break: // namerepair_test.go pins the name-repair pass's planning, its namer routing and its failure logging
internal/reedengine/serverpanes_integration_test.go:204: wrapped break: // TestListServerPanes_ReadsAServerThatIsNotRunningAsNoPane pins that a server killed after it started
internal/reedengine/serverpanes_test.go:3: wrapped break: // The cases are a line it cannot parse, a server that holds no session, a failure of the listing,
internal/reedengine/serverpanes_test.go:89: wrapped break: // Pane ids recorded against another incarnation of the session bind no strand,
internal/reedengine/socketfile.go:73: wrapped break: // removeSocketFileOnceGonePolling removes the socket file as removeSocketFileOnceGone does,
