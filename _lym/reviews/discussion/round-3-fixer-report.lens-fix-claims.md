```yaml
lens: fix-claims
outcome: reported
```

The claims check found two problems: one MEDIUM and one LOW.

**1. [MEDIUM] The kept engine tests depend on the fakes D3 deletes.**
- **Text concerned:** D5's new paragraph says the wiring "stays held by the existing tests on `shuttlefake`, kept as standing fakes until the LLM stand-in exists: `internal/websterengine/recordbatch_git_test.go`, `recoverbatch_git_test.go` and `parentmerge_test.go`". D3's new exemption covers only "what `TestRun_RefusesBeforeSpawn` … builds on through `newRunFixture`".
- **The claim fails:** these three files use the deleted pieces too. This is the same defect as F7, but for the tests D5 now keeps.
  - `newRecordFixtureOver` calls `indexOver(git)` at `internal/websterengine/recordbatch_helper_test.go:120`.
  - `recordbatch_git_test.go:46` reaches it through `restart`.
  - `recordFixture` declares `Git *fakeGit` and `Index *fakeIndex` at `recordbatch_helper_test.go:87-88`.
  - The recover fixture calls `indexOver(git)` at `recoverbatch_helper_test.go:78`.
  - `indexOver` is in `gitfake_test.go:117` and returns `(*fakeIndex, planindex.Index)`.
- **What still works:** with a nil `git`, `indexOver` returns a real `planglyph.NewSlottedIndex` (`gitfake_test.go:118-119`), so these tests consult no fake at runtime.
- **What breaks:** they still need the `fakeIndex` and `fakeGit` types and the `indexOver` helper, which D3 deletes. So the plan cannot both keep these tests and meet D3, the fifth criterion and D4's single-builder rule.
- **Fix:** extend D3's exemption, and D4's builder exemption, to the fixtures of these kept tests.

**2. [LOW] D5's description of the record-batch tests is inaccurate.**
- **Text concerned:** D5 says these are "existing tests on `shuttlefake`" and that record-batch's fork audit is reached "only through `shuttlefake`".
- **The claim fails:**
  - `recordbatch_git_test.go` has no `shuttlefake` reference.
  - Its fork audit comes from the hand-written `recordAudit` (`recordbatch_helper_test.go:40`, `:132`), scripted from `forkReturned()` (`recordbatch_git_test.go:56-60`).
  - `parentmerge_test.go:72` does wrap `recordAudit` in `shuttlefake.EngineSet`.
- **Effect:** "on `shuttlefake`" is accurate only for the recover and wedge tests. `recordAudit` is a stand-in for the fork audit, and D3's stand-in list does not name it.

The other claims check out:
- `RecordDeps.SecretPaths` exists (`recordbatch.go:247`, `:272`).
- `websterengine.RecheckFailedBatch` is the failed-batch re-check (`recheckbatch.go:38`).
- Accept-audit over findings that name no contract file reads no transcript (`contractevidence.go:167-181`).
- `TestRecordBatchCmd_Envelope` and `TestRecordBatchCmd_SecretPaths` run on the CLI fixture's `*shuttlefake.Engine` (`verbs_test.go:93`; `secretpaths_test.go`, `fx.Engine.Audit`).
- The recover tests read `shuttlefake.Engine.LastPrompt` (`recoverbatch_git_test.go:297`), and their fixture's starter is a runner over `shuttlefake` (`recoverbatch_helper_test.go:85-92`).

Throwaway repositories created: none.

Tool calls made:
1. `recordbatch.go`'s `RecordDeps` and the start of `recordbatch_git_test.go`: to check the `RecordDeps.SecretPaths` claim and what the kept record tests stand on.
2. `recordbatch_git_test.go` lines 40-90 and the stand-in uses in `recoverbatch_git_test.go`: to see the kept tests' fixtures, which the context did not show.
3. The `recordFixture` struct and `newRecordFixtureOver`: to check whether the kept record tests use `fakeIndex` or `fakeGit`.
4. `indexOver`, `recordAudit`, and the fixtures of the wedge and recover tests: to check the "on `shuttlefake`" claim and what they depend on in `gitfake_test.go`.
5. The CLI fixture's engine type, the head of `TestRecordBatchCmd_Envelope`, and the audit setup in the record fixture: to check D6's claim that the record-batch CLI tests run on `shuttlefake.Engine`.
