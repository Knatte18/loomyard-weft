The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/heddle-shared-operator-layer/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/heddleengine.TestRender/OrchPromptReachesOnlyOrchSessions:
internal/heddleengine/render_test.go:830: ClaudeOrch: Passages("claude", "orch") = [{lym-orch-rules ## Orch rules
- Keep Haiku workers under 100k context.
- A note is planned or deleted, never left idle.
- Name an entry by its handle, slug and what it does.
- Name menus, settings and buttons in English.
- "Stuck" or "just fix it" at a stop is a go-ahead: settle it with the recommended option.
- At a review escalation over narrower tests only, accept.
- Never run a trial or a Python program yourself. } {lym-glossary ## lym's core glossary

github.com/Knatte18/loomyard/internal/heddleengine.TestRender/ShowAndPassagesWriteNothing:
internal/heddleengine/render_test.go:794: Passages(claude, orch) = [{lym-orch-rules ## Orch rules
- Keep Haiku workers under 100k context.
- A note is planned or deleted, never left idle.
- Name an entry by its handle, slug and what it does.
- Name menus, settings and buttons in English.
- "Stuck" or "just fix it" at a stop is a go-ahead: settle it with the recommended option.
- At a review escalation over narrower tests only, accept.
- Never run a trial or a Python program yourself. } {lym-glossary ## lym's core glossary

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
