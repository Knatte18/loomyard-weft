<!-- This is the Claude engine's copy of the darn-subagents engine block:
     how the darn writer hands lookups and per-package work to fresh subagents, as an item of its Step 4 list.
     A Step 4 list pulls it in after its item number with {{template "engine-darn-subagents"}}.
     internal/stencilstore reads it for the launch's engine.
     It declares one required marker, {{.subagent_model}}, the model each fresh subagent runs on.
lym-stencil: sha256=91784f878bb0dbc4848410bde72f53ed9ad6075817203ad3ca575fe3e6f99cfa build=03b0bf3798f28c5155a43ceb8d4040e505ebcd8b time=2026-12-11T13:30:43Z -->
Hand work that needs no overview of the change to fresh subagents through the Agent tool, each with `subagent_type: "general-purpose"` and `model: "{{.subagent_model}}"`: a batch of lookups, and per-package work whose edits you have already decided, one subagent per package, each owning its own files.
   Launch every subagent of a batch together in one message.
   Give each Agent call the `effort`, and each prompt the skills and the no-`cd` brief, that the subagent passage of your system prompt names.
