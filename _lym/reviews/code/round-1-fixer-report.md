---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The step was restored as proposed, but the red-check showed it passed with patternlint's CRLF-to-LF conversion broken: a one-line overview grows by one byte under CRLF and never crosses the headroom line. The committed overview is now 1,546 ten-byte lines (15,460 bytes), whose CRLF form read as two bytes per line end is 17,006 bytes, past the 15,564-byte line, so the step fails when the conversion is broken."
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposed sentence left out the webster parent branch step, which builds a hub of its own through hubLocation (wiringfamily_pairhub_test.go wiringWebsterParentBranch). The new doc names it among the steps that take a hub of their own."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

# Round 1 fixer-report

F3 is a `decision`-class finding held by the run's parent and is left out here.

## Changes

- **F1, F2, F4, F6** (`c2f262076`, then `02fbb5982` for F1's fixture):
  - F1: `lintStepCommentsAndOverview` runs `AnUntouchedOverviewWithCRLFLineEndingsSucceeds` again, between `ACleanTreeSucceeds` and the base-commit step.
    Both doc comments of the lint family name the step.
    `committedOverview` is now many short lines; see the disposition's reason.
    In `_lym/landing/summary.md`, the "Steps dropped" section is now "Steps kept" and no longer lists the CRLF step as dropped.
  - F2: the report.md preamble now says sharing copies saved few, and the count rose by 747 because the pairs moved into template builds.
    The README entry already stated the rise and is unchanged on that point.
  - F4: `forgeRaddleRun` is deleted; `builderCallCap` is 324, and the summary, the report.md preamble and the README entry say 324.
  - F6: the summary's Registrations bullet names `verbsStubProviderRegistration` and the two templates;
    the beam bullet says the decision chain follows the pairs' origin records and the hub's shortname;
    the "Steps kept" section says the loomcore-ruled hub steps are kept whole.
- **F9, F11** (`5f4045785`):
  `claudeConfigWithBinary` builds `binaryValue` from `verbsStubClaudeEnv`.
  `smoke_test.go` and `smoke_prebootstrap_integration_test.go` match the merge base `3e7486a84` again.
  The "Tier 1" and "tmux-tier" comment wording in `smoke_driverstrand_test.go` and `smoke_helpers_test.go` is restored.
  No repository lint forces either edit: no scan checks subtest names or tier wording, and no `-run` filter names the CamelCase forms.
  Twin: the `verbsStubClaudeEnv` doc said one template serves every test, the claim F6 corrects in the summary; it now says the template holds no test's path.
- **F5** (`4539e3111`): the `OwnerVerdict` alias and `RunOwnerVerdict` var are gone from `export_test.go`; `DriftDepsAt` stays.
- **F7** (`8985f1b3f`): the wiring pair-hub test's doc says which steps write on the shared copy and which take a hub of their own.
- **F8** (`f047531e8`): the await file header reads as proposed.
- **F10** (`85b03bf23`): `pusherTask1Registration` is deleted.
  The pusher test copies `pairHubShape`, whose anchor is "." with the one pair `hubforge.TemplatePairSlug`,
  and every `task1` literal, the ledger `Slug` assertion included, now reads that slug.

## Verification

- `lym gate test --tier 0 ./internal/loomcli`: 1,943 passed, 0 failed.
- `lym gate test --tier 1 ./internal/loomcli`: 2,249 passed, 0 failed.
- `go vet ./internal/loomcli`, `lym loom lint-comments --base 3e7486a84` and `lym loom validate-description` pass.

### Red-checks

- `TestLintVerbs_OverPlainRepositories/CommentsAndOverviewOverARepository/AnUntouchedOverviewWithCRLFLineEndingsSucceeds`:
  with `patternlint`'s `readOverview` keeping CRLF, it failed at `lintfamily_integration_test.go:135` with "exit code = 1, ok = false; want 0, true".
  Its first form, over the one-line overview, passed with the CRLF conversion broken; that led to the fixture change under F1.
- `TestLoomcliTests_StayWithinTheBuilderCallCap`: at a cap of 323 it failed, reporting 324 fixture builder calls, so 324 is the exact count.
- Both breaks were restored and `git status` was clean before the self-check.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings; no set left unchecked.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
