<!-- This is the Claude engine's copy of the assist-fan engine block:
     how an assistant reviewer on Claude runs its lens subagents inside its one turn.
     burler-assist-cluster-fan pulls it in with {{template "engine-assist-fan"}}.
     internal/stencilstore reads it for the assistant's engine.
     It declares no marker.
lym-stencil: sha256=7292805e838000d2f639310d6628f57f73bd13ef7daebbe23dae76fe2feb2f5f build=03b0bf3798f28c5155a43ceb8d4040e505ebcd8b time=2026-12-11T13:30:43Z -->
Run the subagents with the Agent tool, `subagent_type: "general-purpose"`, one call per lens, all in a SINGLE message, as soon as your exploration is done.
Give each call the `effort`, and each prompt the skills and the no-`cd` brief, that the subagent passage of your system prompt names.
A subagent starts with none of your context, so its prompt names, after the boilerplate, the target's files and the fasit's files by path.
The Agent tool returns every subagent's final message in the same turn: never end your turn while a subagent runs.
