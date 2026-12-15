```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points and to the record's `Added after Discussion` entry.

**Decisions**

- **G1.** The board entry's Change section asks to route a tented session's records and board git writes through the broker, run on the host.
- **G2.** It also asks to drop the `bolt-git-objects`, `bolt-git-refs` and `bolt-git-logs` grants from the shipped agent policy and from tenter's test data.
- **G3.** It also asks to add those three directories to the paths the tent check probes for writing.
- **A1.** The parent's entry of 2026-12-15, "Scope: records worktree own-branch commits only", amends the entry and wins where they differ:
  - add the broker's records request;
  - route `CommitRecordsPaths`, `CommitAnchoredPaths` with its trailers form, `CommitEmptyWithTrailers` and `Fabric.Commit`'s weft commit through that request inside a tent;
  - leave the agent policy's grants in place;
  - leave Bolt board commits, Bolt and records pulls, and the grant drop with its probes as follow-ups.

**Per change**

- **C1: the broker's `records-commit` operation.** Traces to A1, the broker's records request.
  - `strandbroker/request.go`: the `Op` doc, and the new `GitAnswer.Commit` field.
  - `decidegit.go`: the `checkGitRequest` case and the `decideGit` case.
  - `handler.go`: `gitFacts` opens the records worktree for this operation, and `runGit` carries `Commit` in its answer.
- **C2: the host side.** Traces to A1, since the request needs a host run.
  - `fabricengine/hostrecords.go`: `OpenHostRecordsGit`, `ReadHostRecordsFacts`, `runHostRecordsCommit`, `treeOverTip` and the `commitIndexFileName` constant.
  - `hostgitrequest.go`: `HostGitRecordsCommit`, `HostGitResult.Commit`, and the split of `ReadHostGitFacts` into `readOwnBranch` and `readWorktreeFacts`.
  - `hostgit.go`: the `openHostGitAt` split. The two splits are refactors that the shared code forces.
- **C3: routing inside the tent.** Traces to A1's four named commit paths.
  - `tentrecords.go`: `TentRecordsCommit`, `InstallTentRecordsCommitter` and `commitOwnRecordsOnHost`.
  - `commitweftpaths.go`: `commitRecordsPathsHeld`, which covers `CommitRecordsPaths`, `CommitAnchoredPaths` and the trailers form, since the trailers form calls `CommitAnchoredPaths`.
  - `recordsgit.go`: `CommitEmptyWithTrailers`, and `commitWeftLocked`, which is `Fabric.Commit`'s weft commit through `runWeftCommit`.
  - Routing inside the shared `commitRecordsPathsHeld` also reaches `remove.go`'s `commitRecordsPathsTry`. That only happens when the path is the own pair's records worktree, so it stays within A1's own-branch records commits.
- **C4: wiring.** Forced by C3, because `fabricengine` imports neither creel nor the broker.
  - `creelcli/hostrecords.go`: `CommitRecordsOnHost`.
  - `cmd/lym/main.go`: the install call.
- **C5: the shared malformed-request way forward**, which now reads "the git shim or a lym verb". Forced by C1, since a lym verb now sends git requests.
- **C6: `refuseEmbedded` pulled out of the stage case.** A refactor forced by C1 reusing it.
- **C7: docs and rule documents.** Forced by C1 to C4.
  - The `doc.go` files of `fabricengine`, `strandbroker` and `creelcli`.
  - The `PATTERN-strand-broker` entry in `PATTERN.md`, and the `pattern/PATTERN-strand-broker.md` background.
  - `pattern/PATTERN-tent-git-writes.md`: its opening paragraph, and the new "The own records commits" section.
- **C8: commit `b38f49c`, which cuts the `PATTERN.md` entry back under its headroom line.** Forced by C7's lengthening of that entry.
- **C9: tests.** Forced by C1 to C3.
  - `decide_test.go`: the `RecordsCommit*` rows.
  - `client_test.go`: the `Commit` field in the answer.
  - `broadhostgitrequest_linux_test.go`: two new subtests.

**Per decision**

- **G1.** A1 narrows it to own-branch records commits. C1 to C4 build that narrowed part. Board commits are deferred by A1, so they are no gap.
- **G2.** Nothing builds it, and A1 defers it. The diff leaves `internal/tenting/agentpolicy` untouched, as A1 requires. Not a finding.
- **G3.** Nothing builds it, and A1 defers it. The diff does not touch the tent check's probes. Not a finding.
- **A1.** Built in full by C1 to C4, with every path it lists routed. The diff makes no board, pull or grant change. Pulls stay in process: `pull.go:579` `commitEmptySnapshot` is unchanged, which matches the ruling.

**Findings:** none. Every change traces to A1 or is forced by a traced change, and every decision A1 leaves in scope is built.

Tool calls: none, since the context already held the decision record, the board entry, the commit log and every diff piece.

Throwaway repositories created: none.
