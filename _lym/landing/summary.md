# Add a survey of what lym lacks against five coding-agent harnesses

Adds `docs/research/harness-gap-survey.md` and its entry in the research index, under "survey — ideas from outside projects".
No production code changes.

## What the report holds

- **Five harnesses, ten areas.**
  OpenHands, Aider, Codex cloud, Claude Code's multi-agent features and Vibe Kanban,
  compared with lym in task intake, planning and review, test gates, sandboxing, parallel runs, recovery, cost control, observability, onboarding and languages.
  One table per harness lists what it offers that lym lacks, each row citing the public page that documents it.
- **lym's side read from code.**
  A short section states what lym holds in each area, with the packages that implement it,
  and the absences the comparison rests on: no spend cap, no OpenTelemetry or metrics library in `go.mod`, a view per hub only, no in-session loop detection, no setup check.
- **Seven gaps ranked** by value to one operator running several hubs, each with a size in non-test Go lines:
  a spend cap per run and hub with live running cost; one view across every hub on a machine; a loop detector inside a session;
  language-server diagnostics per language row; a setup check for a new machine; recurring tasks; reviewer PR comments fed into a fix round.
- **Gaps not worth closing**, each with a one-line reason: other trackers, containers, macOS confinement, cloud runs, best-of-N, checkpoints, OpenTelemetry export and others.
- **Language choice:** Rust first, then C or C++, then Java or Kotlin.
  Rust's `Cargo.lock` and self-contained rustup toolchain fit the farm's existing send-a-distribution and lock-file dependency patterns,
  and `cargo metadata` gives a cheap narrowing scope.
  C and C++ need a new toolchain kind that uses the farm's installed compiler and have no common lock file;
  Java and Kotlin have no lock file for the farm to restore from.
  All three lack a `quarry` grammar, so plan glyph checks stay off until `quarry` gains one.

## Design decisions

- **The fifth harness is Vibe Kanban**, which runs several agent CLIs over a kanban board with a worktree per task.
  Its maintainers announced in April 2026 that the hosted services end and the project continues as community-maintained open source;
  the report states this, and its documentation still covered every area.
- **Sizes are estimates**, set against the line counts of the TypeScript, Python and .NET language wiring already in the tree;
  no prototype was written and no test ran.
- **Unconfirmed vendor features are marked** or left out: Codex cloud's best-of-N attempts are documented only on third-party pages, and the report says so.

## Merge danger

**Door:** two-way
**Blast radius:** docs
