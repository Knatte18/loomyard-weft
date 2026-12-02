```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked everything outside the touched lines that the diff's changes force.

**Per change, the set I found and whether the diff covers it**

1. **`runReport` signature gains `fixers fixerSection`.**
   - Callers: `runReportVerb` (`internal/gatecli/report.go:107`) and `TestGateReport` (`internal/gatecli/report_test.go:123`). No other caller exists. Covered.
2. **`lym gate report` envelope gains `fixers` and `fixer_findings`, and the help text changes.**
   - Readers and docs:
     - the help `Long` text (`report.go:49-53`): covered.
     - `gatecli/doc.go`: covered.
     - `docs/overview.md:318`: covered.
     - `docs/dotnet-hub.md:235-242` describes only the rows. It makes no claim that the new lists contradict, so it is not wrong.
     - `PATTERN-test-speed.md:292` and `internal/gateslot/template.yaml:10` mention only the exemptions, and stay correct.
   - No stencil or spec parses the envelope. Covered.
3. **The `--since` meaning widens to drop fixers spawned before the date.**
   - The help text says so (`report.go:53`), and so does the flag usage string "drop the records started before this date" (`report.go:74`). The usage string stays true for records. Covered.
4. **`readRunFixers` becomes `readKeptFixers`, returning records per row; `ComputeFixers` now tallies them itself.**
   - Callers: `ComputeFixers` and `ComputeSlugFixers` only. There is no other reference to `readRunFixers` in the tree. Covered.
   - `lym report fixers` (`internal/reportcli/fixers.go:66`) calls `ComputeFixers`, whose output is unchanged in shape. Covered.
5. **New `ComputeSlugFixers` and `SlugFixers`.**
   - Docs: the `reportengine/doc.go` "# Fixers" section is extended, and the `fixers.go` file header is updated. Covered.
   - The package doc's opening (`internal/reportengine/doc.go:1-2`) is not updated; see F1.
6. **`Finding.Tag` now carries a records branch name for branch refs.**
   - Precedent: `timing.go:396` already sets `Finding{Tag: branch.Name}` for pair branches, so the existing doc at `report.go:28` ("the run's tag") was already loose. The diff does not newly break it. No finding.
7. **`gatecli` now calls `gitrepo.New`, `TagRefs` and `BranchRefs`, and `fabricengine.RecordsRepoRoot`.**
   - Rules:
     - `PATTERN-gitrepo-client-boundary`: these are go-git local reads through `readGoGit`, and no new runner call is added, so `gitrepoboundary_test.go` pins are untouched.
     - `PATTERN-fabric-boundary`: read-only git through `gitrepo` already has precedent in `reportcli/landed.go:151`.
     - `PATTERN-cwd-resolution`: `reportengine` still imports no `lymcwd`, and `gatecli` does the resolving.
   - Covered.
8. **Commit messages.**
   - No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed.
   - No declared PATTERN changes.
   - No stencil changes.
   - Covered.

**Findings**

- **F1.** Severity: NIT. Class: `consistency`. Location: `internal/reportengine/doc.go:1-2`.
  - The package doc still opens "computes the read-only reports behind `lym report`" and lists only that verb's reports.
  - `ComputeSlugFixers` now also serves `lym gate report`, and its "# One ref snapshot" section (`doc.go:19-24`) says every read goes through `Open`'s snapshot. `ComputeSlugFixers` instead takes refs its caller listed itself.
  - Evidence: `internal/reportengine/doc.go:1-2,19-24` and `internal/gatecli/report.go:118-136`.

**Tool calls**

1. A grep for `runReport(`, `readRunFixers` and `gate report` mentions, plus `gitrepoboundary_test.go` pins: needed to find callers and docs the manifest lacked.
2. The opening of `gitrepoboundary_test.go` and the list of files naming `lym gate report`: needed to confirm what the boundary test pins and which docs describe the verb.
3. The `gate report` lines in `template.yaml`, `PATTERN-test-speed.md` and `dotnet-hub.md`, the `reportengine` doc "# Fixers" section and the `reportcli` fixers mentions: needed to check those docs against the new output.
4. `dotnet-hub.md:228-250` and a grep for stale fixer-episode claims: needed to check the baseline doc and any leftover claim that `lym gate report` holds no fixer episodes.
5. The opening of the `reportengine` package doc: needed to check whether the package-level description still holds.
6. The `Finding` type definition: needed to check whether a branch name in `Tag` contradicts its doc.

I created no throwaway repositories.
