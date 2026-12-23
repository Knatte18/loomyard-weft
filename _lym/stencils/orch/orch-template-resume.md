<!-- This is the resume prompt `lym orch` types after a context clear or compact and uses as the launch prompt when a fresh launch resumes.
     RenderResumePrompt (internal/orchengine/prompt.go) renders it.
     It must render to ONE line: shuttle's Send refuses multi-line text.
     Its markers are {{.role_path}}, the role file to read, and {{.handoff_path}}, the handoff to resume from.
lym-stencil: sha256=7de66cf972aa618e974cffa2b4409a65e7cf8807b1b5174a8324e2651006126d build=e6b0dc58ba80d6e06b88460479f3b8910a65d50e time=2026-12-23T16:15:40Z -->
Read {{.role_path}} in full as your procedure as the hub orchestrator, then read the handoff {{.handoff_path}} and continue from it.
