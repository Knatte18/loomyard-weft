```yaml
lens: fix-way-forward
outcome: reported
```

fix-way-forward: every flow step, standing-fake home and exemption the fix added can be reached from the state it names, except the homes below.

**[BLOCKING] D5 and the D5 criterion keep tests whose fixtures D3 still deletes**

- **Changed text:** D5's new paragraph says the wiring "stays held by the existing tests on `shuttlefake`, kept as standing fakes until the LLM stand-in exists: `internal/websterengine/recordbatch_git_test.go`, `recoverbatch_git_test.go` and `parentmerge_test.go`". The criterion says "`TestParentMergeBetweenForkCommitAndRecordBatch` is kept and passes with unchanged expected values".
- **Summary:** All three tests stand on `fakeGit` or `fakeIndex`. D3 deletes both, and its only exemption covers what `TestRun_RefusesBeforeSpawn` builds on. A plan therefore cannot keep these tests and meet D3 and the fifth criterion at once. This is F7's defect again, at the three new homes.
- **Evidence:**
  - `recordbatch_git_test.go:47` builds through `newRecordFixtureOver`, and `recordbatch_helper_test.go:120` calls `indexOver(git)`, the `planindex` fake. The fixture also has `Index *fakeIndex` (`recordbatch_helper_test.go:88`).
  - `recoverbatch_git_test.go:44` builds through `newRecoverFixtureOver`, which calls `indexOver(git)` at `recoverbatch_helper_test.go:78`.
  - `parentmerge_test.go:27` calls `newBeginFixture`, which calls `newFakeGit()` at line 97 of its helper file. The test then swaps in a real repository, but the fixture still needs `fakeGit` to compile.
  - Neither `_git_test` file references `shuttlefake`. Their fork audit is the hand-written `recordAudit` with `scripted []shuttleengine.ForkAudit` (`recordbatch_helper_test.go:40-41`). So "existing tests on `shuttlefake`" is also wrong for these two files, and `recordAudit` is a stand-in that D3's lists do not name.
- **Way forward:**
  - Extend D3's exemption, plus the matching text in Scope, D4 and the fifth criterion, to the fixtures these tests build on: `newRecordFixtureOver`, `newRecoverFixtureOver` and `newBeginFixture`.
  - Alternatively, require each of these tests to move onto the rig before `fakeGit` and `fakeIndex` go.

**Notes, not findings**

- The re-check flow is reachable. `RecheckFailedBatch` (`recheckbatch.go:38`) runs no audit engine and starts no strand. It needs a seeded batch that failed on its done-checks alone, with a `Digest` and a `DoneCheckReport`.
- The accept-audit flow over findings that name no contract file reads no transcripts (`contractevidence.go:167-181`).

**Tool calls:**
1. Read `recheckbatch.go:20-110`, grepped `recordbatch_git_test.go` for engine and audit use, and grepped `verbs_test.go:741-760`, to see what the re-check flow and the kept tests depend on. My context held only the function's signature.
2. Grepped `recordbatch_helper_test.go`, `recoverbatch_helper_test.go`, `parentmerge_test.go` and `recoverbatch_git_test.go` for the barred fakes and fixture builders, to see whether the kept tests' fixtures use what D3 deletes. My context had not read these helpers.
3. Grepped `newBeginFixture`'s file for fakes, to see whether the parent-merge test's fixture uses `fakeGit`. My context had not read it.

I created no throwaway repository.
