# Probe write grants beneath guarded directories

`tent-policy-prob-followup-5959d9` · Task · enhancement, shuttle

Depends on: [`tenter-config-di-followup-606710`](design-tenter-config-di-followup-606710.md), [`reed-replay-rewrap`](design-reed-replay-rewrap.md), [`ts-worktree-no-node-modules`](design-ts-worktree-no-node-modules.md)

The launch write probe tests a guarded directory at its own path only, so a tent policy that grants write on a subdirectory or file beneath the Claude plugin tree, a repository's hooks directory, lym's install directory or Bolt's config directories goes undetected. The tent-policy-probe run accepted this gap and documented it. Closing it means walking every directory beneath a guarded directory and append-testing every regular file there. Before that lands, measure the walk's time on a real account's plugin tree cache against the check's timeout.

The arbiter of run tent-policy-probe left this work outside the run when it ruled finding F5 of round 1 at Code-Bouncer: Accept the gap: keep probing a directory at its own path only. The fixer states in docs/research/llm-code-run-unconfined.md's outcome, its docs/research/README.md entry, the internal/shuttleengine package doc and the internal/tenting Check and probeScript doc that a write grant on a subdirectory or file beneath a guarded directory (such as one plugin's install directory or hooks/pre-commit) is not detected.
