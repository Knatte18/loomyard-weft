<!-- This is the refusal `lym orch` posts as creel mail when the orchestrator session answers `defer` to a note request that cannot be declined.
     RenderDeferRefusal (internal/orchengine/prompt.go) renders it.
     Its markers are {{.handoff_path}}, the file the session writes its orch note to,
     and {{.note_template_path}}, the template the note follows.
lym-stencil: sha256=975decc31ce9f15b27eaa12325bd792136c882d4669e8e5c3873baa146c661ca build=cad19876175cb363b6609763b50b415f8709437a time=2026-12-15T17:33:57Z -->
Your `defer` was refused: this context cycle cannot be declined, and it is still waiting for your orch note.
Write the note to {{.handoff_path}} following the template {{.note_template_path}}, naming any work still in flight, then end your turn.
If the note is already written, end your turn; no reply is needed.
