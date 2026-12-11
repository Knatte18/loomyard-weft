<!-- This is the Claude engine's copy of the subagent-lookups engine block:
     how a writer sends its independent lookups to fresh subagents in one batch.
     A stencil pulls it in on lines of their own, after the lookups are listed, with {{template "engine-subagent-lookups"}}.
     internal/stencilstore reads it for the launch's engine.
     It declares one required marker, {{.subagent_model}}, the model each fresh subagent runs on.
lym-stencil: sha256=015e5cba6d253048bed0334e44e857ad3d87523fcf74badd3a71ec9875924fc9 build=03b0bf3798f28c5155a43ceb8d4040e505ebcd8b time=2026-12-11T13:30:43Z -->
Send the independent ones as one batch to fresh subagents through the Agent tool, each with `subagent_type: "general-purpose"` and `model: "{{.subagent_model}}"`, all launched together in one message.
Give each Agent call the `effort`, and each prompt the no-`cd` brief, that the subagent passage of your system prompt names.
