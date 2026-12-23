```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing the diff to the board entry's goal points.

**Decisions** (the record has no `Added after Discussion` entries)
- G1: drop the three bullets and the unrun-tests section where a Describe row follows.
- G1b: keep the description review in a recipe where no Describe row follows.
- G2a: give Describe the unrun list through `describe.go` and its stencil, so the landed description names the tests.
- G2b: the list holds for the tree Describe describes, so a test a later verify call ran is not on it.
- G3: keep the two bullets that read the description as evidence (unrecorded parent correction, own-board-entry step).

**Changes to decisions**

| Change | Traces to |
|---|---|
| Rubric and brief form: three bullets and the section dropped | G1 |
| Rubric leading comment on a recipe with no Describe row | G1b |
| New "Do not flag" head on the description's text, in both forms, and the "evidence about the code" wording | G1 and G3, supporting |
| "Claims of agreement" and "A measurement that skips the changed path" narrowed to commit messages | none (finding 2) |
| `unrun_tests` marker, `RubricNotes.UnrunTests` and `reviewRubricNotes` read removed; rubric tests, allowlist and the filling subtest changed | forced by G1 |
| `describe.go`, `landing-template-describe.md`, `describe_test.go`, landingshed `doc.go` | G2a |
| `describewiring.go` created, `wiring.go` shrunk, ratchet lowered to 1468 | forced by G2a: `wiring.go` was at its ratchet and may only shrink |
| `RecordUnrunTests` moved into `verifytree`, both callers changed, `passedVerify` in Weaver, weaver `doc.go` and `run_test.go` | G2b |
| `docs/overview.md`, verifytree `doc.go`, `entries_gate.go` and `seam_enforcement_test.go` comments | forced by G1 and G2a |

**Decisions to changes**
- G1: built.
- G1b: holds with no code. arras, darn and sampler are the only recipes naming the rubric, and each has Describe after the perch. Where Describe is skipped, darn runs no review (budget 0) and sampler lands nothing (`sampler.land` false).
- G2a: built.
- G2b: built in part (finding 1).
- G3: built; both bullets are unchanged.

**Findings**

1. **BLOCKING, design**, `internal/shedrecipe/entries_gatefixer.go:190-191` (site of the fix; the diff leaves it untouched, and the diff's changed record contract is at `internal/verifytree/unruntests.go:17`).
   Summary: the list given to Describe still names tests a later verify call ran, which G2b rules out.
   - The guard pass runs after every passing Darn-Write verify, and in arras after the implementer. It is built with `recordsUnrun` false, so it leaves the record as it is.
   - This run shows it. `.lym/verify/unrun-tests.txt` (18:53) lists `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`. The later guard pass on the same tree, `lym gate test --wait --gate darn-guards`, ran it: `.lym/verify/verify-2.log:29` and `:145` (`--- PASS`).
   - The test is marked `//lym:only darn-guards finalize` (`cmd/lym/filelength_test.go:101`), so the `darn-write` call can never run it. Every darn run that edits such a guard test hits this.
   - If no fix round's verify replaces the record, Describe is told to name the test "as not run", which is false. The diff fixed only Weaver's call.
   - Fix direction: a passing guard call removes from the record the tests it ran. It must not replace the whole record, since it runs marked tests alone and would drop tests that are still unrun.

2. **LOW, scope**, `contracts/stencils/loom/loom-rubric-code-review.md`, "Claims of agreement or improvement" and "A measurement that skips the changed path".
   Summary: the diff drops the change description from both bullets, which the goal does not ask for.
   - The goal names three bullets to drop, and these two are not among them.
   - The change description states the narrowing as a design decision, and its reason (findings on that text would be lost) fits the goal's aim.
   - The first check survives elsewhere: `contracts/specs/loom-final-summary-spec.md`, "Figures", and `landing-template-describe-review.md` check 2.
   - The second check, that a figure's command reached the changed code, has no counterpart in the Describe reviewer's template, so for descriptions it is lost.
   - Fix direction: add that check to the Describe reviewer's item 2, or restore the words in that bullet.

**Tool calls**
- One Bash call: grep of `verify-1.log` and `verify-2.log` for the listed test, its marker in `cmd/lym/filelength_test.go`, and the callers of `resolveGuardsGate`. My context's log search was cut off before `verify-2.log`, and it held neither the marker nor the callers.

No throwaway repository was created.
