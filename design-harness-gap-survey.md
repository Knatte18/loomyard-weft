# Compare lym with five other coding-agent harnesses and rank what lym lacks

`harness-gap-survey` · Task · research, docs · starting · Worktree-Create

## Why

No study has compared lym with other coding-agent harnesses.
The operator wants to know what lym lacks to be a more complete harness, and which new language would give the most.

## What the study does

The writer compares lym with five harnesses, read from their public documentation and repositories only:
OpenHands, Aider, Codex cloud, Claude Code's own multi-agent features (subagents, agent teams, background tasks),
and one more of the writer's choice that runs several agents over a task board or queue.
For each, it lists what that harness offers that lym lacks, in these areas:
task intake and board, planning and review, test and CI gates, sandboxing, parallel runs, recovery after a failure,
cost and token control, observability, onboarding of a new user, and supported languages.

lym's side is read from this repository's code, never from its docs alone.

## Report

One report, `docs/research/harness-gap-survey.md`, with the research index's yaml header:

- a table per harness of the gaps found, each with where the other harness documents it;
- a ranked list of the gaps lym should close, by value to a single operator running several hubs, each with a size in code;
- gaps judged not worth closing, each with a one-line reason;
- a language section: of Rust, Java or Kotlin, and C or C++, which one to add first,
  judged by what lym's language table (`internal/langtable/languages.yaml`) and the farm need for it.

## Caps

- Five harnesses, no more.
- Public web pages and public repositories only; the writer installs, clones or runs no other harness.
- The writer runs no test, trial or benchmark; the study changes no production code.
- Each gap the report ranks becomes a note only when the operator picks it after reading the report.
