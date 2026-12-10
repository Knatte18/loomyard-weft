---
verdict: APPROVED
findings:
  - id: F1
    carries: F3
    severity: MEDIUM
    class: decision
    location: _lym/landing/summary.md:1
    summary: The record's D11 criterion asks the change description to name which of D1 to D10 it carries, but neither the description nor any commit names them, and the rubric's tooling-names rule counts naming the decision record in the change description as a finding.
    fix: "Defer to the run's parent, who rules between two choices: accept the description without D-numbers, since the rubric forbids naming the decision record there and the description already names each change it carries by content (families, registrations, stencils, serial tests, builder call cap, docs, figures); or add to _lym/landing/summary.md a line under \"What changes\" mapping each change to the decision it carries (D1, D6, D7, D8, D9 and D10), accepting the tooling-name exception the criterion asks for. No entry was added to the decision record since the previous round, so the ruling is still outstanding."
prior:
  - id: F1
    status: resolved
    answer: lintStepCommentsAndOverview runs AnUntouchedOverviewWithCRLFLineEndingsSucceeds after ACleanTreeSucceeds, over a committed overview of short lines whose CRLF form, read as two bytes per line end, would cross the headroom line; the summary no longer has a dropped-steps paragraph.
  - id: F2
    status: resolved
    answer: The preamble now reads that sharing copies saved few and the count rose by 747 because the pairs moved into template builds; the README entry states the rise too.
  - id: F3
    status: open
    answer: Held by the parent and no added entry settles it; carried as F1.
  - id: F4
    status: resolved
    answer: forgeRaddleRun is gone, builderCallCap is 324, the package's test files hold 324 builder call sites, and the summary, the report preamble and the README entry all quote 324.
  - id: F5
    status: resolved
    answer: export_test.go keeps only DriftDepsAt.
  - id: F6
    status: resolved
    answer: The summary now names verbsStubProviderRegistration and the two templates, says the decision chain follows origin records and the shortname, and says the loomcore-ruled hub steps are kept whole.
  - id: F7
    status: resolved
    answer: The doc comment now names the landing, drift verdict and Go driver steps as writers on the shared copy and lists the steps that take their own.
  - id: F8
    status: resolved
    answer: The header now says a step that needs a pending dependency or a fresh merge record takes a hub copy of its own.
  - id: F9
    status: resolved
    answer: verbsStubClaudeEnv is the only spelling of LYM_SHUTTLE_CLAUDE in internal/loomcli.
  - id: F10
    status: resolved
    answer: pusherTask1Registration is gone; the pusher family copies pairHubShape and uses hubforge.TemplatePairSlug.
  - id: F11
    status: resolved
    answer: smoke_test.go and smoke_prebootstrap_integration_test.go show no diff against the base, and the two other smoke files keep no reworded tier comment or renamed subtest.
---

### [MEDIUM] The change description does not name which decisions it carries

**Location:** `_lym/landing/summary.md:1`

**Issue:** Carried from round 1's F3, which the parent holds.
The D11 criterion asks the description to name which of D1 to D10 it carries.
The rubric's tooling-names rule counts naming the decision record in the description as a finding.
No added entry rules between the two, so the finding stays with the parent.

## Focus settled

- **Stub claude variable.** In `internal/loomcli`, `verbsStubClaudeEnv` (`smoke_helpers_test.go:114`) is the one spelling of `LYM_SHUTTLE_CLAUDE`.
  `verbsStubProviderRegistration` builds the binary value from the constant.
  The other literals of the name sit in `internal/shuttleengine/claudeengine` and `internal/orchcli` tests, which the diff does not touch.
  Not a defect.
- **CRLF lint step.** `lintStepCommentsAndOverview` keeps every step of the deleted `TestLintCommentsCmd_OverARepository`, CRLF step included, with identical assertions.
  The committed overview is now 1,546 ten-byte lines, so a CRLF read as two bytes would cross the headroom line, and the step is stronger than at the base.
  The summary says every step of the old tests is kept, and that matches.
- **Builder call cap.** The package's test files hold 324 call sites into `internal/hubforge` and `internal/gitkit`, leaving out `HermeticGitEnv`; I counted them by grep, after checking that no import is aliased and that the only comment matches name `HermeticGitEnv`.
  `builderCallCap` is 324.
  The summary, the report preamble and the README entry all quote 324.
  Commit `5205fa4d4`'s message says 325, the count before the round-1 fix dropped `forgeRaddleRun`; that is history, and `c2f262076` records the change.

## Observations this incremental round may not raise

This round raises a new finding only at BLOCKING.
The points below fall short of that, so they are no findings.
They are listed for the parent to weigh.

- `internal/loomcli/pusherfamily_integration_test.go`, `PushNowWakesAndExitsAtAHeldLock`: the step before it, `RescueKeepsOneBranchUntilTheTipIsRewritten`, runs on the same copy.
  Through `rescueRunTips` (`prepush.go`), it writes the pair's `RecordsKey` ledger entry with `Worktree` and `Slug`.
  So the push-now step's `found`, `Worktree` and `Slug` checks now pass whatever the verb writes; only `PushNow` still tests the verb.
  At the base, `TestPusherCmd_PushNowWakesAndExitsAtAHeldLock` ran over a hub of its own, where all four checks tested the verb.
  No `Loosened-Check:` trailer names it.
- `internal/loomcli/recordsfamily_pairhub_test.go`, `recordsCarryOverStep`: the goto snapshot step before it leaves an undecodable plan-ahead record behind.
  The substring status check "only the support log left dirty" is then even looser than at the base.
- `internal/loomcli/parkedrun_integration_test.go`, `GotoToItsOwnRowThenAPendingDependencyParksItAgain`: the step before it leaves the status at Dependency-Await, so the step may no longer start from the Ahead-Await row its name says.
  I did not trace whether `parkAtAheadAwait`'s call rewrites the status.
- Pair slugs that a registration builds are repeated as literals in the steps that read them, in `wiringfamily_treescope_test.go`, `readsfamily_pairhub_test.go` with its sibling reads files, `readsfamily_landing_test.go` and `historyfamily_beamhub_test.go`.
  `recordsfamily_beam_test.go` and `wiringfamily_autonomy_test.go` name theirs as constants.
- The doc of `TestWiring_SeamsReadConfigAndRecordsOverAPairHub` says the circling refusals run first, but `PairSlugOfAnswersEachWorktree` runs before them.
  It also says "No step is parallel: the steps share the repository", which does not hold for the steps that take their own copy.
