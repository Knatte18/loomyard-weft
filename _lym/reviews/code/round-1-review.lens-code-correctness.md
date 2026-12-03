```yaml
lens: code-correctness
outcome: reported
```

Every changed function and branch traced; no BLOCKING defect turned up. One MEDIUM and two LOW findings.

**Cases run, `cmd/lym/researchpreamble_test.go`:**
- `parseResearchIndex`:
  - Empty index gives no entries, which the caller's floor catches. Correct.
  - An entry on the last line gives no outcome, and the caller reports it. Correct.
  - An entry `- [x](a.md "title")` or `* [x](a.md)` does not match the entry pattern, so the report is skipped with no failure. See finding 3.
- `parseResearchPreamble`:
  - Empty file: `lines[0]==""` gives the title error. Correct.
  - Title followed only by blank lines: `start==len` gives "no fenced preamble". Correct.
  - Unclosed fence gives its own error. Correct.
  - Empty yaml block: `Decode` returns EOF, reported as "not the five fields: EOF". Correct.
  - Extra key: `KnownFields` refuses it. Correct.
  - `date: 2026-12-03` is a timestamp-tagged scalar into a string field; yaml.v3 sets `n.Value`. Correct.
  - All-digit or `e`-bearing commit keeps its literal text. Correct.
- `researchPreambleProblems`:
  - Empty fields each give a "missing" line, and the shape checks skip empty values. Correct.
  - `status: done` gives the out-of-four error. Correct.
  - `declined.` gives an empty reason, so it is flagged. Correct.
  - A declined outcome that does not open "declined" passes as a reason. Acceptable.
  - Superseded with an empty outcome gives both "missing" and "no link". Correct.
- `linksExistingFile`:
  - `../x/report.md` from a nested dir: `path.Clean` resolves inside `fsys`. Correct.
  - A target escaping the root gives a `Stat` error, so false. Correct.
  - `#anchor` is cut. Correct.
  - A target that is a directory, or the report itself, returns true. See finding 2.
- `researchOutcomeDisagreement`:
  - acted-on with an outcome opening "open;" is flagged. Correct.
  - acted-on with an outcome opening "opened…" gives word `opened`, which passes. Correct.
  - acted-on with an outcome opening with a backtick gives an empty word, which passes. Correct.
  - open with "open;" agrees.
  - declined with "Declined" (capital) gives an empty word, which is flagged. Strict but consistent.
- `researchPreambleFailures`:
  - Index read error is returned.
  - Missing report: a failure is recorded and the loop continues.
  - Entry with no outcome: reported, the preamble is still checked, and the disagreement check is skipped. Correct.
  - Output is sorted.
  - `listed` counts matched entries. Correct.
- `TestResearchPreamble_FailuresNameTheBreak`, traced by hand:
  - `ExtraField` gives "line 6": the open block has five lines, so model is line 6. Correct.
  - `MalformedDateAndCommit` sorts commit before date. Correct.
  - `IndexEntryWithoutAnOutcome` gives line 3. Correct.

**Cases run, other changed code:**
- `internal/darnengine/spec.go` `reportPassage`:
  - `reportDir=""` returns "". Correct.
  - `reportDir="docs/research"` fills `report_index` as `docs/research/README.md`, and `stencil.Fill` is satisfied, since the stencil uses all three markers. Correct.
  - `reportDir="notes"` in a repository with no `notes/README.md`: the passage orders a preamble that a nonexistent index "defines", and orders the report listed "in that index". See finding 1.
- `internal/fabriccli/roleguard.go` `benchPairAdmitted`:
  - darn+research is admitted.
  - darn+docs, darn+light and tapestry+research are refused.
  - No record is refused.
  - An undecodable record returns the error. Correct, as the decision intends.
- `benchPairWayForward` names `research`. Correct.
- `internal/retroengine` `TaskProfile = ResearchProfile`: `TaskFields` gives profile `research`, and `run_settings` writer `opus` layers on top. Correct.
- `internal/runprofile/template.yaml`:
  - docs: `darn {writer}` only.
  - research: `opus[medium]` with `report_dir`, drift off, Code round 1/2, reviewer `opus[medium]`.
  - `Load` lists six names. Correct.
  - Hub reconcile: per `runprofile/doc.go:55`, a key the file holds as its base takes the template's new value, so `report_dir` drops and `research` is gained. Correct.

**Findings:**

1. **MEDIUM**, design, `contracts/stencils/darn/darn-fragment-report.md:9-10` (and `internal/darnengine/spec.go:221-225`).
   The report passage now applies to every `darn.report_dir`, not only `docs/research`. It always tells the writer to open the report with "the preamble the index `&lt;report_dir&gt;/README.md` defines" and to list it "in that index with an outcome that opens `open`".
   `darn.report_dir` is a general hub setting (`internal/darnengine/template.yaml:7`, "worktree-relative directory the darn writer commits the task's report under"). A hub or repository whose report directory has no such README gets an instruction it cannot follow. The writer is then pushed to invent an index and a preamble format.
   Evidence: stencil lines 9-10; spec.go fills `report_index` unconditionally; template.yaml:7.

2. **LOW**, design, `cmd/lym/researchpreamble_test.go:172-180` (`linksExistingFile`).
   A superseded outcome passes when its link points at any existing path, including a directory such as `../foo/` or the report's own file. The rule asks for a link to "the report of the study that replaced it".
   Evidence: `fs.Stat` succeeds on directories; there is no self-path or regular-file check (lines 174-176).

3. **LOW**, design, `cmd/lym/researchpreamble_test.go:61,87-104` (`researchEntryPattern` / `parseResearchIndex`).
   An index entry in an unexpected shape is skipped silently and its report goes unchecked. Examples: a link with a title or a space in its target (`[x](a.md "t")`), a `*` bullet, or an indented entry.
   Only the floor of 100 guards against this, which catches a wholesale miss, not a single entry.
   Evidence: the pattern `^- \[[^\]]*\]\(([^)\s]+)\)` and the `continue` on no match.

Tool calls:
1. Read `internal/stencil/stencil.go` `Fill`/`FillWith`, `darn-fragment-report.md`'s markers and its engine variants. My context did not show whether `Fill` refuses the new `report_index` key or whether engine-specific report stencils exist.

No throwaway repositories created.
