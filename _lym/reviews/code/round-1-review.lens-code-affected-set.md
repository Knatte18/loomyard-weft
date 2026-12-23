```yaml
lens: code-affected-set
outcome: reported
```

Task: fork review under the lens `code-affected-set`, covering what the diff's changes force outside the lines it touches.

**List: change, affected set, covered or not**

1. **The list's new reader is Describe, so it must hold for Describe's tree.** I took every call that runs tests before Describe.
   - Writer and fix-round verify gates (`entries_gate.go:317`): covered.
   - Weaver's plan-level verify: covered.
   - Guard pass (`entries_gatefixer.go:191`, `recordsUnrun` false): **not covered**, F1.
   - Weaver batch gates (`strand.go:181`): the plan-level verify runs after them, so nothing is left stale.
2. **Three review bullets and the `unrun_tests` rubric marker dropped.**
   - Brief form, marker allowlist, `RubricNotes`, `ReadRubric`, `reviewRubricNotes`, the tests and the seam comment: covered.
   - Recipes naming the rubric (arras, darn, sampler): each has a Describe row after the perch. In darn, the entry gate skips Describe only when the perch is off too.
   - Tapestry reaches the rubric through its Arras block: covered.
   - `burler-step-fix.md:88` "Change description rule" is conditional on an edit, so it stays valid.
   - `loom-fragment-test-economy.md:16` is a writer's rule, and "Do not flag" settles the review side: no finding.
   - The dropped check that the description names the unrun tests, now the Describe reviewer's to hold: **not covered**, F3.
3. **New `unrun_tests` marker in the Describe template.** `DescribeTable`, its doc comment, the fixture stencil, the table test, landingshed's `doc.go` and `docs/overview.md`: covered.
4. **`WriteUnrunTests` replaced by `RecordUnrunTests`.** No caller or mention of the old name is left. Both callers, both package docs and the weaverengine test: covered. `verifytree` already imported `gateslot`.
5. **`describeTable` moved out of `wiring.go`.** The file-length ratchet entry (1468) matches the file, and no doc names the moved code: covered.
6. **Study acted on, proposal 2 of the retro.** Report preamble and index entry: **not covered**, F2.
7. **PATTERN rules.** No PATTERN changes are declared, and the range carries no `Pattern-Departure:` trailer. `PATTERN-gate-slot` still describes the sites correctly.

**Findings**

**F1. BLOCKING, design. `internal/shedrecipe/entries_gatefixer.go:190-191`**
- **Summary:** The guard pass runs after the verify gate and leaves the unrun-tests record alone. Describe is then told that tests this later verify call ran and passed are "not run".
- **Rule broken:** The goal says "a test a later verify call ran is not on it."
- **Evidence from this run:**
  - `.lym/verify/unrun-tests.txt`, written 18:53:07, names `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`.
  - `.lym/verify/verify-2.log:145`, finished 18:54:12, shows that test passing. `verified-tree.yaml` records that call as `--gate darn-guards`, on the same tree and commit as the writer's pass.
  - `cmd/lym/filelength_test.go:101` marks the test `//lym:only darn-guards finalize`, so the writer's key always skips it.
- **Reach:** It recurs for any changed test marked for `darn-guards` when no later recording call replaces the list. If a fix round's call replaces it, that call's own key skips the test and lists it again.
- **Fix direction:** On a passing guard run, remove from the record the tests that run's log shows ran. Do not replace the whole record, since the marked-scope call names no unrun tests and a replacement would drop tests that are still unrun. The comment at line 190 changes with it.

**F2. BLOCKING, design. `docs/research/retro/retro-20261223-153109/report.md:3-10` and `docs/research/README.md:488-489`**
- **Summary:** The diff carries out proposal 2 of this study, but both places still say "open; nothing has yet acted on the study."
- **Rule broken:** `PATTERN-research-preamble`: "A change that acts on a study, declines it or replaces it updates the report's preamble and its index entry in the same change".
- **Evidence:** The board entry names the report as its source, and the diffstat's only docs change is `docs/overview.md`.
- **Fix direction:** Keep `status: open`, since the other five proposals are not touched here, and make both outcomes say that proposal 2 is done and how. `bug-hunt-runs` in the same index (`README.md:490-491`) has that form.

**F3. MEDIUM, consistency. `contracts/stencils/landing/landing-template-describe-review.md:27-47`**
- **Summary:** The Describe reviewer is never given the unrun-tests list, so it cannot see that a listed test is missing from the description.
- **Second effect:** Check 2 there reports "A claim the diff, the run records or the measured figures do not bear out". A correct "not run" line has no source the reviewer can read, so it may be reported as unsupported and then removed.
- **Evidence:** The template's "What to read" list and its checks 1 to 4 name no such list. The diff puts the marker only in the writer's template (`landing-template-describe.md:47-56`) and drops the rubric bullet that held this check.
- **Fix direction:** Give the reviewer's template the same `unrun_tests` value and one check: each listed test the diff still adds or edits is named as not run.

**Tool calls**
1. Read `PATTERN-research-preamble`, the retro report's head and its index entry: the manifest held only proposal text from the report, not the rule or the outcome lines.
2. Read the test-economy, loosened-check and run-limits fragments and searched contracts, docs and code for texts on reviewing the description: the test-economy fragment was truncated in context and the other two were unread.
3. Searched for mentions of `wiring.go` and read the overview's darn and Describe passages: not in context.
4. Searched both verify logs for the listed test, with the file times and its `//lym:only` marker: the earlier search was cut off before `verify-2.log`.

No throwaway repository was created.
