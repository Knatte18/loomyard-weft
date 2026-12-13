---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Fixer report, round 1

## Changes

- **F1** (commit `c4d848fb3`): the green rule in `fixScopeRules` now names the changed Go packages as targets,
  or no target when no Go package changed or the hub's scoper is not `go`.
  The `fixScopeRules` doc comment and the FixScopeSource bullet in `internal/burlerengine/doc.go` state the same rule.
  The unverified fact was read in `internal/gatecli/doc.go`: explicit targets replace `{targets}` verbatim,
  and under the `python` scoper `{targets}` are test file paths, under `dotnet` a test project path.
  So a source directory is no valid target there, and naming none is right.
- **F2** (commit `f309e2de6`): removed the two prose assertions and their doc-comment line from `TestComposePrompt_FixScope`,
  with `Loosened-Check` trailers.
  Red-checks:
  - Before the removal, both rules were inverted in the prompt and `TestComposePrompt_FixScope` still passed.
    This confirms that the two assertions could not catch an inverted rule.
  - After the removal, `no git` was put into the source-scope string,
    and `TestComposePrompt_FixScope/source` failed with `output unexpectedly contains "no git"`.
- **Self-check follow-ups** (commit `5f55af7e8`): the sentence about `--guards` no longer hangs off the computed-scope clause,
  and both doc comments limit the guard tests to a scoper that accepts `--guards`.
- **Change description** (`_lym/landing/summary.md`, not committed by this round):
  it states the new green rule and no longer says the test asserts the two removed phrases.
  `lym loom validate-description` passed.

`lym gate test --guards ./internal/burlerengine` passed before each of the F2 and self-check commits,
and after the F1 edit before its commit.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal, LOW (guard sentence hangs off the target clause): fixed.
- fix-proposal, LOW (doc comments claim guard tests under every scoper): fixed.
- fix-code-consistency, MEDIUM (change description stale): fixed.
- fix-code-consistency, LOW (doc comments claim guard tests under every scoper): fixed, merged with the fix-proposal finding.
- fix-code-consistency, LOW (guard sentence hangs off the target clause): fixed, merged with the fix-proposal finding.

## Disputed

None.

## Deferred

None.

## Rulings

None.
