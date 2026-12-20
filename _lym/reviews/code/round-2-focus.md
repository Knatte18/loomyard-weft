---
round: 2
focus:
  - "internal/heddlecli/cli_integration_test.go, flow RendersAcrossWorktreesAndAnchors, step RenderSeedsAndWritesThePrime: the flow reanchors a pair at backend, which leaves /backend/<path> lines in the exclude file all worktrees share. Can the step's exclude assertion fail when the render seeds no root-level /<path> line for the prime?"
  - "internal/heddlecli/cli_integration_test.go, all flows: where an assertion matches by substring or presence against files or state shared across steps or worktrees, can leftovers from an earlier step satisfy it, so that a rule the deleted subtests checked is no longer checked?"
  - "internal/heddlecli/cli_integration_test.go, runFlow and its doc comment: when a step stops through requireOK or requireRefusal (both call Fatalf), does the failure output name the step, and does the comment say what the code does?"
  - "The comments above t.Run(\"EntryOverrideAndImportVerbs\") and t.Run(\"RendersAcrossWorktreesAndAnchors\") in internal/heddlecli/cli_integration_test.go: does each match what its flow's steps set up, rely on and check?"
  - "_lym/landing/summary.md and the commit messages, including 8d91ced's statement that every rule the subtests checked is a step of a flow: is each claim about coverage and about where the before and after figures were measured borne out?"
---
