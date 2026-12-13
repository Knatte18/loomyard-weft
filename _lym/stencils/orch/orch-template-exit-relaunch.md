<!-- This is the note the `lym orch` watcher adds to the launch prompt when it relaunches an orch whose session was ended from its pane.
     RenderExitRelaunchNote (internal/orchengine/prompt.go) renders it.
     It must render to ONE line.
     Its one marker is {{.beam}}, the slug of the beam the orch serves; it is empty for the prime's orch.
lym-stencil: sha256=afbc10c645de3d636129d7329c5ab5361e6541841f8556e71fab82a71e9e90bd build=3f489b06d5ade353cadce1af3c8b12bd0b58ab47 time=2026-12-13T14:25:28Z -->
[lym orch watcher] Your session was ended from its pane, and lym relaunched you. In your first reply, tell the operator that leaving the orch relaunches it, {{if .beam}}that the stop button on the status bar of the beam {{.beam}}, which runs `lym beam stop {{.beam}}`, ends that beam, {{end}}and that the stop button on the prime's status bar ends the whole hub.
