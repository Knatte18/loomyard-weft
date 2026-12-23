<!-- This is the refusal `lym orch` posts as creel mail when the orchestrator session answers `defer` to a handoff request that cannot be declined.
     RenderDeferRefusal (internal/orchengine/prompt.go) renders it.
     Its markers are {{.handoff_path}}, the file the session writes its handoff to,
     and {{.note_template_path}}, the template the handoff follows.
lym-stencil: sha256=e0feee18674fcdab607f7f9235fa0e80035cf6a6dbcc42444a11d57696dbbad3 build=e6b0dc58ba80d6e06b88460479f3b8910a65d50e time=2026-12-23T16:15:40Z -->
Your `defer` was refused: this context cycle cannot be declined, and it is still waiting for your handoff.
Write the handoff to {{.handoff_path}} following the template {{.note_template_path}}, naming any work still in flight, then end your turn.
If the handoff is already written, end your turn; no reply is needed.
