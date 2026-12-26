```yaml
lens: code-affected-set
outcome: reported
```

Task: review what the diff forces outside the lines it touches (lens code-affected-set).

**Affected sets**

1. **`import` refuses a vetted issue with an edited text; the refusal wording changed.**
   - Covered: `boardcli/doc.go`, the import `--help`, `boardengine/doc.go`, `board-intake-spec.md`, `docs/security.md`, `docs/overview.md:558`, and the `TestIntakeFlow` rows that assert "came after the vetting" and "some were deleted".
   - My search found no other text that quotes the old refusal.
   - `role-intake.md`, `autonomy-kind-intake.md` and `beam-template-intake.md` point to `lym board intake rules` and restate no rule, so they stay correct.
2. **Naming an issue as waiting now starts the time a reading counts from.**
   - The outputs that name one are `intake start`, `autonomyengine.waitingLine`, `floodLine`, the dobby's conclusion line and `WaitsForVetting`.
   - The orch is covered by the spec. An operator at a terminal is not (finding 3).
3. **`intakeCaller.recordVerdicts` takes a time.** All three callers are updated: `strandListing`, `intakeImport`, `issueToClose`.
4. **`import` now always resolves the geometry.** Covered: `hubRepo` already refuses `--board-path` first (`cli.go:55`), and `unresolvedRun` still fails at the repository.
5. **New `IssueRead.ReadAt`, `Repo.IssueEdits`.**
   - Covered: `hubissues/doc.go`, the fake inbox's `/graphql` route, the token test, the tier4 contract test.
   - Not covered: the overview's package line (finding 1) and the tier4 file header (finding 2).
6. **New file `intake-waiting.json`.**
   - Covered: `lymdirs`, `hubgeom`, `intakeagent/doc.go`. It goes through `internal/state` with its lock under `.lym`, which fits PATTERN-lym-files and PATTERN-tolerant-records.
   - PATTERN-sole-parsers does not list `intake.json` either, so I raise nothing there.
   - Not covered: the overview's package line (finding 1).
7. **New kit `internal/testkit/issuerec`.**
   - Covered: the `overview.md` kit list and the README's source lines.
   - Not covered: the gate's kit list (finding 4).
8. **Declared PATTERN changes, stencil wording, commit message.** No PATTERN change is declared and no stencil changed. The commit has no `Pattern-Departure:` trailer, and I found no departure that needs one.

**Findings**

1. **LOW, consistency, `docs/overview.md:329-330`.** The package lines are stale.
   - `internal/hubissues` is described as list, read, comment, close and trust verdict, without the edit times.
   - `internal/intakeagent` is described with only "its record of the strand and the issues it works", without the waiting record that outlives the agent.
   - Evidence: `docs/overview.md:329-330`, `internal/intakeagent/doc.go:1,19-24`, `internal/hubissues/issueedits.go`.
   - Fix: add both to the two lines.
2. **LOW, consistency, `internal/hubissues/hubissues_realgithub_test.go:1`.** The header says the file "reads pull requests of a public repository on real GitHub through Repo's issue calls". The test now also reads the edits of issue 68 of a second repository, `cli/cli`, through GraphQL.
   - Evidence: the same file, lines 1 and 154-162.
   - Fix: name the second repository and the edit read in the header.
3. **LOW, design, `internal/boardengine/intake.go:141` (`WaitsForVetting`).** An unvetted import now records the naming time, but its refusal only asks for "the number of comments the operator read".
   - It does not say that an earlier reading does not count. The only text that does is the spec's section for the orch (`board-intake-spec.md:22-23`).
   - An operator at a terminal who has already read the issue follows the refusal, and an edit made between that reading and this refusal passes.
   - The outdated refusal does say to read the issue again (`intake.go:169`).
   - Fix: have the way forward say that the operator reads the issue from now on.
4. **LOW, consistency, `internal/gatecli/guardscan.go:29`.** `recordingKits` lists only `tmuxrec` and `ghrec`, so `--guards` does not pick the `issuerec` replays when only `internal/hubissues` changes.
   - `TestIntakeFlow` in `internal/boardcli` replays them through `hubissues`, so a change to how the answer is read could break it unseen by a targeted `--guards` call.
   - `internal/gatecli/stepsdoc.go:29` names the same two kits.
   - Against it: `kdekit` and `promptrec` are not listed either, and the `issuerec` replay ignores the query sent, so it would not show a changed query.
   - Fix: add the kit in both places, or reject this on the existing precedent.

**Tool calls (5)**
- Search for the names of the `.lym/beam` record files: the manifest did not show which docs and code list them.
- Search for the old refusal wording and for mentions of `hubissues` and the recording kits: the manifest lacked these readers.
- `hubissues/doc.go`, other GraphQL uses and the command-level intake tests: only diff hunks or file names were in context.
- `internal/gatecli/guardscan.go`, `stepsdoc.go` and the `hubissues_test.go` header: the second search showed that the gate lists recording kits by path.
- `internal/testkit/doc.go` and the kit and package lines of `docs/overview.md`: needed to see where kits and packages are described.

I created no throwaway repository.
