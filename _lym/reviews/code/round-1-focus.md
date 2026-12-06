---
round: 1
focus:
  - "internal/battencli/overviewweave.go: does the Weaver path show batch count, each batch's cards and card count, and per-batch and per-agent time and tokens, from existing records only, with finished batches' figures kept after they end?"
  - "internal/battencli/overviewweave.go: does the webster path show batches, cards per batch, time and tokens per batch and agent, and Merriam's own time and tokens, as the added decision asks?"
  - "internal/battencli/overviewweave.go: the 30-second per-worktree cache and the re-parse of changed transcripts and the master session; look for stale figures, a shared-state race, an unhandled missing or partial state file or transcript, and an agent matched to the wrong session by strand name."
  - "internal/battencli/overview.go and cli.go: the 217-line change to the existing overview; does it keep the behaviour of rows other than the implementer row, and does it add new recording where an existing record already holds the figure?"
  - "Token and time arithmetic: sums over batches and agents, totals on the batch count line, and unfinished agents or batches whose end time is unset."
  - "internal/battencli/overview_test.go and overviewweave_test.go: any assertion widened or removed against the base; tautological expected values; per-helper tests that a public-surface test already covers; tests that pin static prose."
  - "docs/overview.md and commit message 829b50efe: do the claims match the diff; does the repository prose name the tooling that wrote the change; does the repository's own constraints document require other docs for this change?"
---

Seed focus for round 1 from reading the decision record and the diff stat only; no finding is pre-judged.
