```yaml
lens: code-affected-set
outcome: reported
```

Task: review the diff through the code-affected-set lens. That means finding everything outside the changed lines that the diff's changes now leave stale or wrong.

**Per change: the affected set I found, and whether the diff covers it**

1. **New op `records-commit` (`HostGitRecordsCommit`) in `GitRequest`/`HostGitOp`, plus the broker's decide and handler branches.** Other readers of the op kinds:
   - The gitshim (`internal/gitshim/read.go:39`, `run.go:229,310,317`) never sends a records commit, so its own `Op` doc is still correct. Covered.
   - `internal/strandbroker/doc.go`, `decidegit.go` header and `fabricengine/doc.go` are updated. Covered.
   - `docs/overview.md:439` still describes the broker's git request as "the rules on what a stage, commit or reset may reach". Not covered (F3).
2. **New `GitAnswer.Commit` and `HostGitResult.Commit` fields.**
   - `client_test.go` asserts the field travels; `runGit` maps it. Covered.
3. **Wording of the `malformedGitRequest` way forward.**
   - Searched tests for the old text and found none. Covered.
4. **`refuseEmbedded`, extracted and now also used for a records commit.**
   - Its message and way forward ("the stage reaches…", "stage the other paths by name") reach a lym verb's records commit. Not covered (F4).
5. **`RunHostGitOperation`'s `ErrRefMoved` way forward ("run the git command again") now also answers a records commit.** Not covered (F5).
6. **PATTERN files and the change description.**
   - The `PATTERN-strand-broker` entry and background are updated. Covered.
   - The `PATTERN-tent-git-writes` background gains its section, but its "Placement and rules" section is left stale (F2).
   - The `PATTERN-tent-git-writes` entry in `PATTERN.md` is unchanged, yet the change description claims both entries name the new operation (F1).
   - The directive declares no PATTERN changes, so "Declared PATTERN changes landed" has nothing to check.
7. **`openHostGitAt`, `readOwnBranch` and `readWorktreeFacts`, factored out of `OpenHostGit`/`ReadHostGitFacts`.**
   - Callers and the existing broad test are unchanged and still drive the code path. Covered.
8. **`InstallTentRecordsCommitter`, wired in `cmd/lym/main.go` beside `InstallHostMergeRunner`, documented in `creelcli/doc.go`.** Covered.
9. **Commit messages.** Neither commit carries a trailer, and no departure from the answer key needs one. Nothing to judge.

**Findings**

- **F1 — LOW, consistency.**
  - Location: `_lym/landing/summary.md`, "What changes" section.
  - Summary: the description says "PATTERN-strand-broker and both PATTERN.md entries name the new operation". The diff changes only the `PATTERN-strand-broker` line in `PATTERN.md`. The `PATTERN-tent-git-writes` entry (`PATTERN.md:33`) is unchanged and still speaks only of the code store.
  - Evidence: `001-root.diff`; `PATTERN.md:33`.
  - Fix: correct the claim, or extend the `PATTERN-tent-git-writes` entry.
- **F2 — LOW, consistency.**
  - Location: `pattern/PATTERN-tent-git-writes.md`, "Placement and rules" rule.
  - Summary: the rule still reads that the broker "acts only in the worktree the caller's pane identity record names, on the pair's own branch read from its slug and the code store's local branches". The new "own records commits" section, and the updated `PATTERN-strand-broker` bullet, now let it act in the records worktree on the records branch.
  - Evidence: `PATTERN-tent-git-writes.md` "Placement and rules" (around line 63) against `006-pattern.diff`.
- **F3 — LOW, consistency.**
  - Location: `docs/overview.md:439`.
  - Summary: the `internal/strandbroker/` entry describes "the typed git request with the rules on what a stage, commit or reset may reach" and does not mention the new records commit.
  - Evidence: `docs/overview.md:439`.
- **F4 — LOW, design.**
  - Location: `internal/strandbroker/decidegit.go`, `refuseEmbedded`.
  - Summary: a records commit refused here gets "the stage reaches a nested repository or gitlink" with the way forward "stage the other paths by name". The caller is a lym verb whose pathspecs the agent does not choose, so that way forward cannot be taken. The doc comment also still says it "refuses a stage".
  - Evidence: `decidegit.go` `refuseEmbedded` and its records-commit case in `decideGit`.
- **F5 — LOW, design.**
  - Location: `internal/fabricengine/hostgitrequest.go`, `RunHostGitOperation`.
  - Summary: a records commit whose branch moved answers "way forward: run the git command again". The caller is a lym verb, not a git command, and `creelcli.CommitRecordsOnHost` passes that text through.
  - Evidence: `hostgitrequest.go`, the `ErrRefMoved` wrap in `RunHostGitOperation`; `creelcli/hostrecords.go` error wrap.

I created no throwaway repositories.

Tool calls:
1. Grepped the repo for the old way-forward and "stage, commit or reset" wording, for every switch on the op kind outside the changed files, for test assertions on the embedded refusal, and for the `PATTERN.md` tent-git-writes entry. My context held no repo-wide search for the readers of these strings and constants.
