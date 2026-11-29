---
round: 1
focus:
  - "Review range: `git diff d6bf845b02830b97292d6da29ce834e9203289ef..HEAD` showed no commits at seed time, and `_lym/landing/summary.md` says the change is configuration only. Settle what the diff itself must hold for the amended board entry, and which claims in the summary the committed diff, or its absence, bears out."
  - "The setting the summary names: read `env.vars.GOFLAGS` in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/config/env.yaml` as evidence for the summary's claims. Does it carry what the board entry asks, and does it reach the processes the summary says it reaches, agent sessions included?"
  - "The board entry's precondition, that no agent workflow relies on absolute `runtime.Caller` paths in a raw build: check the summary's claim of a single production caller (`RepoRoot` in `tools/internal/devbin`), its fallback under a relative path for each way it is run, and test or helper code that a raw build or run could reach."
  - "The summary's test claim: read the GOFLAGS merge in `internal/gateslot/pool.go` and the tier env handling to settle whether an inherited `-trimpath` leaves every test run unchanged, including tiers or commands whose own env sets GOFLAGS."
  - "Merge danger: check the `**Door:**` and `**Blast radius:**` lines of `_lym/landing/summary.md` against the rubric's Merge danger bullet, given that the change is to what a config setting gives every process of this repository's checkouts."
---

Seeded from the decision record's `## Goal`, the change description and the state of the review range.
