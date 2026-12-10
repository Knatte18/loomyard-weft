# Gate fixer reply

Fixed: `TestClaudeTermsOnlyInClaudePlaces_SpecsAndGoLiterals` flagged "system prompt" in `orchPromptIntro` and `orchPromptText` (`internal/heddleengine/orchprompt.go`).
ORCH.md is a reader's copy of what the orch's Claude session gets, never a launched prompt, and the orch runs on Claude alone.
Following the existing `overview.go` entries for HEDDLE.md, I added two `claudeLiteralAllowlist` entries with reasons in `contracts/stencils/engineterms_test.go` (commit 33877dbac).
Product code is unchanged.

`lym gate test --gate darn-write` now passes: tier1 1252/1252 and guard tier0 202/202.

Left: none.
