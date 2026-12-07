---
round: 1
focus:
  - "Rope invocation: do the Python rename instruction an implementer receives (webster stencils, docs/python-hub.md, language config) all name `uv run --no-project --with rope python`, and does a hub following them leave the project's dependencies unchanged?"
  - "Check coverage: does every path that starts a batch or card with a Rename (begin-batch, recover-batch, Weaver, any other) run the check before the work starts, and does a refusal leave run state clean and retryable?"
  - "Unchecked hubs: what happens when language.rename_tools has a rule but language.rename_checks is empty or absent, including on an existing Python hub, and does that meet the entry's ask that lym check the configured tool is runnable?"
  - "Check execution in internal/languageconfig/renamecheck.go: working directory, shell and platform handling, hangs or timeouts, exit code and output reporting, and whether it respects the repository's rules on spawning processes and gate slots (see the pattern/PATTERN-gate-slot.md and internal/verifyrun/run.go changes)."
  - "Config trust: is language.rename_checks, which runs shell commands, protected from every override source an agent or a checkout can write?"
---
