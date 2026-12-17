```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the board entry in the decision record.

**Decisions.** The record is a decision record alone, with no `Added after Discussion` entries. Goal points come from the board entry's `## Idea`:

- **G1** — make the brokered commit fast and keep it synchronous; a refusal reaches the agent at once.
- **G2** — writes stay on the git CLI.
- **G3** — aim: a plain commit costs about one git process and one socket round trip.
- **G4** — before it answers, the broker needs only the own branch, read once per session and kept; the ref compare-and-swap settles the branch move.
- **G5** — every other check runs only for the operation that needs it, or after the answer:
  - (a) the unfinished-operation check is a stat;
  - (b) floor and reflog only for an operation that can move the branch backwards;
  - (c) the nested-repository walk only on `add`, keeping its answer until the worktree changes;
  - (d) logging runs after the agent has its answer.
- **G6** — measure first where the time goes, step by step, the hooks apart from the broker.
- **G7** — cut what the measurement shows costs most.
- **C1–C4** — the candidates:
  - C1: one round trip for a stage and its commit;
  - C2: facts read in-process, floor and reflog only for a backwards move;
  - C3: no walk on a commit, only on `add`;
  - C4: one git process for the commit.
- **G8** — the change description gives figures before and after.

**Changes → decisions**

- **X1** — `OpenHostGitFor` (`hostgitrequest.go:139-146`), the `checkStart` flag in `openHostGitAt` and the extracted `checkHostGitStart` (`hostgit.go:106-157`), and the broker's `gitFacts` calling `OpenHostGitFor` (`handler.go:170-172`): traces to G7 and G1 (one of three tenter starts removed).
- **X2** — `commitTree` (`hostgit.go:226-237`), `Commit` delegating to it, and `runHostCommit` committing the tree it already wrote (`hostgitrequest.go:506`): traces to G7 (a second confined write-tree removed).
- **X3** — `OpenHostGit` and `OpenHostRecordsGit` passing `true` (`hostgit.go:103`, `hostrecords.go:22`): forced by X1.
- **X4** — test block in `broadhostgit_linux_test.go:136-156`: forced by X1.
- **X5** — `fabricengine/doc.go:89-91`: forced by X1 and X2.
- **X6** — `gitshim/doc.go:25-26` figure: traces to G8 (forced doc of the cost the change moves).
- **X7** — commit 4dcd12e6 "Format the changed source files": no-op formatting within the files above, so no scope of its own.

No change traces to nothing.

**Decisions → changes**

- G1: X1, X2.
- G2: kept; no write leaves the CLI.
- G3: not reached. One tenter start of about 140 ms remains; the summary accounts for it ("nearly all of the host's cost").
- G4: none. Accounted in the summary: the own-branch read is part of the 2 ms facts read.
- G5(a): already so (`ReadUnfinishedOperations` stats).
- G5(b): already so (`readTargetFacts` runs only for a reset); the summary accounts for it.
- G5(c): the walk on `add` only is already so (`hostgitrequest.go:205`) and accounted. Keeping the answer until the worktree changes: none, and not accounted.
- G5(d): none, and not accounted.
- G6: partial. The host-side steps are measured; the hooks and the whole brokered commit are not.
- G7: X1, X2.
- C1: none; accounted (hooks run between stage and commit).
- C2: none needed; accounted (already so).
- C3: none needed; accounted.
- C4: none, and not accounted.
- G8: host-side figures before and after only (X6 and the summary); no whole-commit figures.

**Findings**

1. **MEDIUM, scope** — `_lym/landing/summary.md:43-51` and `internal/gitshim/doc.go:25`.
   G6 asks to measure where the time goes step by step, with the hooks apart from the broker, and G8 asks for figures before and after. The run measured only the host's open, facts, run and close.
   The summary says outright that it does not measure "the whole brokered commit or the hooks". It also leaves out the shim's own steps, the socket round trip and the broker's placement reads. So a whole-commit figure exists neither before nor after, and the hooks' share is unknown.
   Evidence: summary.md lines 43-51; board entry, decision-record.md lines 32 and 42-43.

2. **LOW, scope** — `internal/strandbroker/handler.go:63`.
   G5(d) asks that logging run after the agent has its answer. `logGitServed` is still deferred inside the serve function, so it runs before the encoded answer returns.
   The summary's "Candidates not taken" does not mention this.
   Evidence: handler.go line 63; decision-record.md line 30.

3. **LOW, scope** — `internal/fabricengine/hostgitrequest.go:494-514`.
   C4 (one git process for the commit) is neither built nor accounted for. `runHostCommit` still runs:
   - the confined `write-tree`;
   - `CommitTree` of the tip;
   - `WriteCommitTree`;
   - the ref move in `moveOwnRef`;
   - `CommitSubjects` for the printed line.

   The facts read before it adds the `RefSHA` runs in `PairOwnBranch` (`hostgit.go:64`) and `readHeadFacts` (`hostgitrequest.go:230`). The summary's list of candidates not taken skips C4, though its table suggests the plain git processes are cheap.
   Evidence: hostgitrequest.go lines 494-514; summary.md lines 64-70; decision-record.md line 40.

4. **LOW, scope** — `internal/fabricengine/hostgitrequest.go:205-209`.
   G5(c) asks that the walk for nested repositories keep its answer until the worktree changes. The walk still runs on every stage, with no kept answer.
   The summary calls the "only on `add`" half already done but does not address the caching half.
   Evidence: hostgitrequest.go lines 205-209; summary.md line 69; decision-record.md line 29.

Tool calls: none; the inherited context held everything the lens needed. No throwaway repository created.
