# Card 38 — shedadapters-cut

**Custom:**
- `internal/shedadapters/archive_test.go`
- `internal/shedadapters/attachprobe_test.go`
- `internal/shedadapters/bouncer_amendment_test.go`
- `internal/shedadapters/bouncer_circling_test.go`
- `internal/shedadapters/bouncer_clear_test.go`
- `internal/shedadapters/bouncer_commit_test.go`
- `internal/shedadapters/bouncer_config_test.go`
- `internal/shedadapters/bouncer_decision_test.go`
- `internal/shedadapters/bouncer_escalation_test.go`
- `internal/shedadapters/bouncer_fixture_test.go`
- `internal/shedadapters/bouncer_judge_test.go`
- `internal/shedadapters/bouncer_parent_test.go`
- `internal/shedadapters/bouncer_reentry_test.go`
- `internal/shedadapters/bouncer_replay_test.go`
- `internal/shedadapters/bouncer_seed_test.go`
- `internal/shedadapters/bouncer_skip_test.go`
- `internal/shedadapters/bouncer_stalemate_test.go`
- `internal/shedadapters/bouncer_usage_test.go`
- `internal/shedadapters/bouncer_verdict_test.go`
- `internal/shedadapters/bouncer_verify_test.go`
- `internal/shedadapters/bouncerfacts_test.go`
- `internal/shedadapters/bouncerfiles_test.go`
- `internal/shedadapters/bouncerprompt_test.go`
- `internal/shedadapters/burler_test.go`
- `internal/shedadapters/burlerfix_test.go`
- `internal/shedadapters/burlerreview_assist_test.go`
- `internal/shedadapters/burlerreview_halt_test.go`
- `internal/shedadapters/burlerreview_test.go`
- `internal/shedadapters/circling_test.go`
- `internal/shedadapters/circlingevidence_test.go`
- `internal/shedadapters/command_test.go`
- `internal/shedadapters/ctx_test.go`
- `internal/shedadapters/escalation_test.go`
- `internal/shedadapters/escalationfacts_test.go`
- `internal/shedadapters/focus_test.go`
- `internal/shedadapters/gateattempts_test.go`
- `internal/shedadapters/multillm_test.go`
- `internal/shedadapters/parentseat_test.go`
- `internal/shedadapters/round_test.go`
- `internal/shedadapters/round_unix_test.go`
- `internal/shedadapters/roundcontext_test.go`
- `internal/shedadapters/roundfiles_test.go`
- `internal/shedadapters/roundsnapshot_test.go`
- `internal/shedadapters/rubric_test.go`
- `internal/shedadapters/sessionusage_test.go`
- `internal/shedadapters/settlerecord_test.go`
- `internal/shedadapters/targetsnapshot_test.go`
- `internal/shedadapters/weaver_test.go`
- `internal/shedadapters/webster_test.go`
- `_lym/landing/test-cut-figures.md`

**After:**
- `1-measure-before`
- `33-shedadapters-cap-rules`
- `34-shedadapters-decision-rules`
- `35-shedadapters-entry-rules`
- `36-shedadapters-producer-rules`
- `37-shedadapters-flows`

**Intent:** Delete the narrow tests of `internal/shedadapters` that a kept row or flow covers, by the method `## Shared Decisions` names under "Deletion by the redundancy report".
The report runs as `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/shedadapters -out .scratch/test-redundancy-test-cut-shed.md`;
the package holds no `tier2` test, so `tier2` stays out of the tags, and the report file is not committed.
Every test it lists whose rule a table of cards 33, 34, 35 or 36, `TestBouncer_Flow`, `TestProducers_Flow` or a kept test holds is deleted, as is every test D5 deletes:
a wording pin such as a prompt or notice text test, a lower package's own answer such as `internal/shuttleengine`'s usage reading, a past finding no kept test needs, and a case past its rule's branch rows.

Kept whatever the report says: the failed-write test of `internal/shedadapters/circling_linux_test.go`;
`TestBouncer_Stalemate` and `TestBouncer_CarriedFindingDeferredAgain`, which hold the stalemate rule no row holds, since its reads walk earlier rounds one by one and cannot be staged ahead;
`TestBouncer_DecisionEscalation`, which holds `settleDecisionContinue`'s branches;
`TestBouncer_Reentry`, which holds `reenterUnchanged`'s re-entry over an unchanged subject; and the new tables and flows.
A test carrying `//testtiming:keep` is judged like any other; its marker goes with it.

The rig's clones fold: where two helpers of `internal/shedadapters/roundfiles_test.go` or `internal/shedadapters/bouncer_fixture_test.go` build the same file or Bouncer, one stays and the other's callers move to it,
so no test file keeps its own copy of a rig helper. A helper, wrapper or fixture nothing reads after the cut goes.

The run before the cut decides what goes: a test goes by the report only when that run marks it removable, since only the removable set may go together;
any other candidate is judged on its own against the kept rows and flows.
Before deleting, the card copies that run's stderr line `redundancy: <pkg> (<n> tests)` and its candidate list into its figures section, since the next run splices over the package's section of the report.
A case past its rule's branch rows, or a past finding, whose case broke before or guards a record or run state becomes a row of the table or flow that holds its rule instead of going, as D5 keeps it.
After the cut the same command runs again, and its stderr line and candidate list join the figures section as the proof that no kept test became uncovered.
Then the card runs `lym gate test --wait --no-carry --tier 1 ./internal/shedadapters` and holds the package's `tier1` git calls and processes to its before row (D6);
past either, it trims a flow or deletes a further covered test before it ends, never `lym gate baseline raise`.
Each comment in the package's files, `internal/shedadapters/doc.go` and `pattern/*.md` that names a deleted test, helper or file is updated to its replacement or drops the name (D8),
found with `grep -rn` over the repository, `.scratch`, `.lym` and `_lym` excluded, for each deleted name;
`docs/benchmarks/` and `docs/research/` are left as they are.

Budget: the package ends at most 15000 test lines (18051 at the merge base) and at most 191 top-level tests other than `TestMain`,
and its `tier1` git calls and processes end at most at its before figures.
Under `## Deleted tests` of `_lym/landing/test-cut-figures.md` the card adds an `internal/shedadapters` section:
one line per deleted test naming the row or flow now holding its rule, or naming it a wording pin, a lower package's own answer, a past finding with no kept break, or a case past its rule's branch rows.
