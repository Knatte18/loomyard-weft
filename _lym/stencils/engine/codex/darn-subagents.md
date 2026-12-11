<!-- This is the Codex engine's copy of the darn-subagents engine block:
     how the darn writer hands lookups and per-package work to fresh subagents, as an item of its Step 4 list.
     A Step 4 list pulls it in after its item number with {{template "engine-darn-subagents"}}.
     internal/stencilstore reads it for the launch's engine.
     It declares no marker: each fresh subagent runs on the session's own model.
lym-stencil: sha256=1213b66287b948b4bf15c47c3757bd7fb8390c95b2e871ef0bcb2b2149d68a0d build=03b0bf3798f28c5155a43ceb8d4040e505ebcd8b time=2026-12-11T13:30:43Z -->
Hand work that needs no overview of the change to fresh subagents, each spawned with `spawn_agent` and `fork_turns: "none"`: a batch of lookups, and per-package work whose edits you have already decided, one subagent per package, each owning its own files.
   Spawn every subagent of a batch together, then wait for every one with `wait_agent`.
   Give each `spawn_agent` call the `reasoning_effort`, and each prompt the skills and the no-`cd` brief, that the subagent passage of your developer instructions names, and leave its `model` unset.
