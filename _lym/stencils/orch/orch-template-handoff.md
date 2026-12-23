<!-- This is the handoff request `lym orch` posts as creel mail to the orchestrator session in the handoff-requested phase.
     RenderHandoffInstruction (internal/orchengine/prompt.go) renders it.
     Its markers are {{.handoff_path}}, the file the session writes its handoff to,
     and {{.note_template_path}}, the template the handoff follows.
lym-stencil: sha256=a0495a12b548e031f444dee8aae8d4686a79a5f2a02fc1532daba73b1f842cb6 build=e6b0dc58ba80d6e06b88460479f3b8910a65d50e time=2026-12-23T16:15:40Z -->
Your context is about to be cycled: write the handoff to {{.handoff_path}} following the template {{.note_template_path}}, then end your turn.
No reply is needed; the cycle starts once the handoff exists at the end of your turn.
