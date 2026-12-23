```yaml
lens: code-scope
outcome: reported
```

Task: trace this diff to the decisions in the board entry's `## Goal` and the record's `Added after Discussion` entries (lens code-scope).

**Changes, and the decision each traces to**

| Change | Traces to |
|---|---|
| `finalize_pr_test.go`: rows and shared assertions cut, two rows merged | G1. `TestFinalize_PullRequest` keeps its name (G2). |
| `prreview_test.go`, `prreview_wait_test.go`: rows and checks cut; `TestWithSection` and the no-text wait test removed | G1 |
| `prreview_session_test.go`: table replaced by one flow | G1; D3 keeps "the tree dirtied at the stop" |
| `t.Parallel` added to `TestPRReview_Wait`, its rows and `TestPRReview_ReEntryPastAnEndedReviewGatesTheHeadBeforeAnyPush` | None (finding 1) |
| `beamdescribe_test.go` trimmed; `describe_test.go` and `describereview_test.go` deleted | G1 |
| `config_test.go`: accessor, optional-key, missing-config and local-override tests cut; one retired local key folded into the defaults test | G1 |
| `confignotice.go` added; `configChangeNotice` calls `namedConfigKeys` | G3, G6 |
| `finalize.go`: `beamsetting` import dropped, doc comment shortened | Forced by G3 |
| `confignotice_test.go`: `TestNamedConfigKeys`, tier0, six rows | G3, G5 |
| `finalize_test.go`: `TestFinalize_ConfigChangeNotice` removed | G5 |
| `filelength_test.go`: 1421 → 1406 | G3 |
| `loom-landing.md`: three stand-in rows updated | G4 |
| `no-fake-other-modules.md`, `test-cut-fault-study.md`, `docs/research/README.md`: outcomes updated | Forced by G1 and G4: the outcomes and index describe this cut |

**Decisions, and the changes that build each**

- **G1, content of L4 and L5 (only rows that guard a risk or stay under D2):** built by the test cuts above. The kept tests of D3's pull-request, PR-Review, description and config rows all stand. `TestFinalize_AGitHubLandingWaitsForTheParentsPushBeforeTheLock` stands untouched in `locallanding_rules_test.go:18`. `TestReadPullRequestFacts` is not on D3's list, but the change description names it as an exempt table. I checked the presence of kept tests here, not the risk of each deleted row.
- **G2, `TestFinalize_PullRequest` keeps its name:** built (`finalize_pr_test.go:26`). I did not judge whether it still holds what the pattern background says.
- **G3, D10 whole and the lowered ratchet entry:** built. All five outcomes have a row, and the account key has two. Production grows by 25 lines against "about ten", and the change description gives the reason, as D12 asks.
- **G4, emptied stand-in rows updated:** built.
- **G5, own file, tier0 table, faked landings gone:** built.
- **G6, `namedConfigKeys` unexported and called by `configChangeNotice`:** built.
- **Added entry "Approved; every part also waits for the fault study":** a scheduling decision, so no code is due. The study is in the tree, and the board entry carries its two additions to D2.
- **Added entry "Ten parts in place of fifteen":** built; L4 and L5 land as one part, in two commits.

No facts struct, step enum or extra pure function appears, and production changes only in `finalize.go` and `confignotice.go`.

**Findings**

1. **NIT, class `scope`, `internal/landingshed/prreview_wait_test.go:99` (also :402 and :462).**
   - Summary: the diff makes the wait tests parallel, which no goal point or added entry asks for and no trimmed row forces.
   - Evidence: the base version of the file has no `t.Parallel` call. Commit `3553e6750` and `_lym/landing/summary.md` ("now run in parallel") both state the change, but neither gives a reason tied to the task.
   - The change is disclosed, harmless in scope terms and in line with `scribe:golang-testing`. A sentence giving the reason in the change description would settle it; reverting it is not needed.

**Tool calls (4)**
- `decision-record.md`: my context held only a summary, and the lens needs the goal and added entries word for word.
- Diff stat, commit messages, and the docs, `cmd` and `finalize.go` hunks: the summary did not hold the hunks to group.
- `_lym/landing/summary.md`, the rubric's scope text and a `session-ends` grep: only paraphrased in my context. The grep found no Go file under `internal` that plays the recording through the two forms I searched for, and the change description already says it is left in place.
- `t.Parallel` lines in the diff and at base, remaining row names, and the location of two kept tests: the summary did not list them.

I created no throwaway repository.
