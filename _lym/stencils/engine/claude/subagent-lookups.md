<!-- This is the Claude engine's copy of the subagent-lookups engine block:
     how a writer sends its independent lookups to fresh subagents in one batch.
     A stencil pulls it in on lines of their own, after the lookups are listed, with {{template "engine-subagent-lookups"}}.
     internal/stencilstore reads it for the launch's engine.
     It declares one required marker, {{.subagent_model}}, the model each fresh subagent runs on.
lym-stencil: sha256=c485d5bfce0404e794e4cd92cf1b77c56723d2369c28a3302f9caa239dec9a0d build=42a3895e0192cb67b4e12f0fdeac569a94549765 time=2026-12-18T12:12:21Z -->
Send the independent ones as one batch to fresh subagents through the Agent tool, each with `subagent_type: "general-purpose"` and `model: "{{.subagent_model}}"`, all launched together in one message.
Give each Agent call the `effort`, and each prompt the no-`cd` brief, that the subagent passage of your system prompt names.
A fresh subagent sees none of this session, so each prompt carries its whole question and asks for a short answer naming files and the spans or members that answer it.
A fork does not serve here: it inherits this session's whole context.
