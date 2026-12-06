```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what each change forces outside its own lines, and whether the diff left any of it wrong.

**Per change, the affected set found**

- **The four re-recorded JUnit files and their `sources.txt` lines.**
  - Readers: `junit_test.go` `TestReadJUnitResults` (updated), `tierrun_test.go:676-687` (counts and failure names unchanged, so still right), `farmattempt_integration_linux_test.go:347` (copies `passed.xml` byte for byte, path-blind, so still right), `TestPytestJUnitContract` and `recordedExitCodes` (exit codes unchanged, so still right), `redfirstpython_integration_test.go` rows (names unchanged, so still right).
  - Provenance documents: `sources.txt`, commit 206194069's message and `_lym/landing/summary.md` all claim the files are what a real run wrote. Commit a4f207 then hand-edited the paths, so these three are left wrong. See F1.
- **New `class-parametrized.xml` and `testdata/pytestsuite/app/`.**
  - Readers: the contract test's `pytestRecordings` (covered), `copyPytestSuite` (made recursive, so covered), the two red-first rows (covered).
  - No other test reads `pytestsuite`. A grep over `internal/` matches only `junit_integration_test.go`.
- **`farmRig.listenerEnv` and the change to `pair()`.**
  - Every caller of `pair()`, through `startFarm`, gets an empty `listenerEnv` and so behaves as before. Covered.
  - The field's doc limits it to the listener a pairing starts. A listener that a later gate call starts gets only `callEnv`. No test other than the Python one sets the field. Covered.
- **New farm Python test reading `docs/python-hub.md`'s build block.**
  - The guide's `## The farm` section says the anchor must hold the `.venv` that `gate.build` makes, and the test matches it. No doc change is forced.
  - `PATTERN-gate-farm` lists no per-language round-trip test, so it needs no entry. No doc names a missing Python round-trip test, so nothing goes stale.
  - The `//lym:only upkeep` rule in `PATTERN-test-speed` covers only tests that build a .NET project, so leaving the marker off is correct.
- **`testdata/pythonwheels` and its README.** No reader besides the new test. The README's SHA-256 values match `sha256sum` of the committed wheels. Covered.
- **Declared PATTERN changes:** the directive declares none, so there is nothing to land.
- **`Pattern-Departure:`, `Loosened-Check:` and `Root-Cause:` trailers:** none in the range.
  - The `TestReadJUnitResults` CollectionError row changes its expected lines to the new recording's and loosens nothing.
  - The farm test's dropped command comparison is in a file new to the range, so no test at the base loses an assertion.

**Findings**

F1. **BLOCKING · design** · `internal/gatecli/testdata/junit/collection-error.xml:1` and `internal/gatecli/testdata/junit/passed.xml:1`, with `internal/gatecli/junit_test.go:57`
- After the pytest run, commit a4f207 hand-replaced the run's real path with the made-up `/home/user/rec2/suite/...`. The diff output of `git show a4f207cb9` shows `junit_test.go` changing from `'/home/knatte/Code/.../python-real-pytest-weft/.lym/scratch/rec2/suite/test_broken.py'` to `'/home/user/rec2/suite/test_broken.py'`.
- This breaks `PATTERN-test-stand-ins`: a recording comes "from the real thing, never written by hand" and a test "writes no new content into one".
- It also leaves `sources.txt:1,3` wrong. It names a bare `python3 -m pytest` run with no edit, and that command cannot produce these bytes.
- Fix: record again from a directory whose path carries no weft token, for example through `TestPytestJUnitContract -record-junit`, which runs in a test temp dir. Then update the `TestReadJUnitResults` expected line to the real path.

F2. **MEDIUM · consistency** · `_lym/landing/summary.md` ("They are now the files that real pytest 9.1.1 runs wrote") and the message of commit 206194069
- Both claim the recordings are real pytest output. a4f207 later rewrote their paths by hand, so the change description's claim is not borne out by the diff.
- Fix: after F1's re-record, the claim holds again. Otherwise the description must say the paths were edited.

No throwaway repositories created.

Tool calls:
1. Grep for readers of `pytestsuite`, `testdata/junit` and the old `/work/` path, plus the farm section of `docs/python-hub.md`. My context lacked the other readers and the guide's farm text.
2. `tierrun_test.go` recording references, `PATTERN-gate-farm.md`'s held-by list, and doc mentions of the round-trip tests. I needed to check for stale doc or pattern members.
3. Other readers of the four recordings outside the known tests. My context lacked `farmattempt` and `tierrun` uses.
4. `tierrun_test.go:676-690`. I needed to see that its asserted counts and names survive the re-record.
