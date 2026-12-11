<!-- This is the note the `lym orch` watcher adds to the launch prompt when it relaunches an orch whose session was ended from its pane.
     RenderExitRelaunchNote (internal/orchengine/prompt.go) renders it.
     It must render to ONE line.
     Its one marker is {{.beam}}, the slug of the beam the orch serves; it is empty for the prime's orch.
lym-stencil: sha256=29dbcb9769f22e6db3f108e1b86fd2c95e5f9107baf6318fe982b9074cb8d929 build=5bd72d861662b945503be16c472de994b713fc0d time=2026-12-11T08:17:12Z -->
[lym orch watcher] Your session was ended from its pane, and lym relaunched you. In your first reply, tell the operator that leaving the orch relaunches it, {{if .beam}}that the stop button on the status bar of the beam {{.beam}}, which runs `lym beam stop {{.beam}}`, ends that beam, {{end}}and that `lym area stop`, run from a host shell, ends the whole hub, or, for a hub that runs in no area, the stop button on the prime's status bar.
