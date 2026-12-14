---
round: 2
focus:
  - "internal/sourceformat (step.go Step.Run and putBack, format.go Format, rustfmt.go rustfmtTool): rustfmt given a changed file may also rewrite the out-of-line child modules it declares (mod x;). Does every path through the step, including failures and early returns, leave the worktree matching what it commits, and do docs/rust-hub.md's Formatting section and internal/sourceformat/doc.go describe what happens to files rustfmt rewrites unasked?"
  - "internal/sourceformat/rustfmt.go manifestEdition and the rustfmt invocation in format.go: is each file formatted under its own crate's edition, for a virtual workspace, a member whose edition differs from the root's, a member using edition.workspace = true, and a package with no edition? Do TestManifestEdition, docs/rust-hub.md and internal/sourceformat/doc.go match the behaviour?"
  - "internal/gateslot/template.yaml, the counter list, the per-counter results rules and the scoper row list: does it name every counter and row the code accepts, and state what a nextest tier requires and refuses as the code enforces it?"
  - "docs/rust-hub.md, the opening sentence and the Tiers section: does the doc state correctly which of a Rust project's tests the preset's build step and tiers run, doctests included?"
  - "The meaning of ResultsFileStaysLocal: do internal/langtable/counters.go, the BarResultsFile and RunFacts.ResultsFileStaysLocal comments in internal/farmcore/placement.go, the printed cause in internal/gatecli/farmroute.go and any test asserting that cause agree, for a nextest tier as well as the others?"
---

The entries point at the areas the fixes are expected to touch.
