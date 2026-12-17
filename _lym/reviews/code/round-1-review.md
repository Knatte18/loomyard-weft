---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/gitshim/doc.go:25
    summary: The package doc puts the host's part of a commit at 394 ms right after the 201 ms it gives for the whole brokered commit, and never says the two came from different setups, so the part reads as larger than the whole.
    fix: "In internal/gitshim/doc.go, rewrite line 25 so it names the setup difference that _lym/landing/summary.md line 51 states. For example: \"Measured on Neve on 2026-12-17 as the median of 20 runs, under a real tenter on a test hub and so not comparable with the figure above, the host's part of such a commit fell from 394 ms to 140 ms.\" The other choice is to drop the 2026-12-14 whole-commit figure. Keep line 26 as it is."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md:43
    summary: "The board entry asks the run to measure where the time goes step by step, with the hooks apart from the broker, and to give before and after figures. The change description gives host-side figures only and says it does not measure the whole brokered commit or the hooks."
    fix: "The missing figure is the time of a whole brokered `git commit -m` of one changed file through the shim and the broker, with the hooks' share apart. It is needed at the merge base f3a30d6b2335baee396300173acb9c84280d4e75 and at HEAD, under one setup. The before figure takes a build of the merge base, which the fixer cannot make, so the run's parent chooses one of two things: accept that the figures cover the host's part alone, as summary.md lines 43-51 say; or have the whole-commit figure, hooks apart, measured at both commits under one setup and added to the change description's Figures table."
  - id: F3
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md:64
    summary: "The change description's \"Candidates not taken\" list leaves out three asks of the board entry: one git process for the commit, logging after the agent has its answer, and keeping the nested-repository walk's answer until the worktree changes."
    fix: "Add three bullets to the \"Candidates not taken\" list in _lym/landing/summary.md. (1) One git process for the commit: runHostCommit (internal/fabricengine/hostgitrequest.go:494-515) still runs the confined write-tree plus plain git for the tip's tree, commit-tree, the ref move and the commit line. The table puts a plain git run at about 2.5 ms against about 140 ms for the one tenter start, so merging them saves little. (2) Logging after the answer: logGitServed (internal/strandbroker/handler.go:63) still runs in a defer before the answer is returned. Give the reason it was left, and if no figure was taken, say its cost was not measured. (3) Keeping the walk's answer: embeddedUnder still walks on every stage (hostgitrequest.go:205-209). Say this is so and why it was left. Unverified: the cost of the log line and of the walk, which no figure in the range gives."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/strandbroker/handler.go#logGitServed
    summary: "A commit refused by an unapproved policy now comes back as an exit-1 answer instead of a broker error, so the broker's served-log line records only outcome 1 and loses the policy reason it used to log. An admission refusal of a commit also now reaches the caller before the policy refusal does."
    fix: "In logGitServed (internal/strandbroker/handler.go), when err is nil and answer.ExitCode is not 0, add a \"stderr\" attribute holding strings.TrimSpace(answer.Stderr) to the logger.Warn call. Read answer only when err is nil, as servedOutcome does now. In _lym/landing/summary.md, under the \"The policy check moves, it is not dropped\" decision, add that for a commit an admission refusal now comes before the policy refusal, and that the policy refusal reaches the shim as a git answer without its former `git: ` prefix."
---

### [MEDIUM] The gitshim doc puts the host's part above the whole commit

**Location:** internal/gitshim/doc.go:25

**Issue:** Line 24 gives 201 ms for a whole brokered `git commit -m`, and line 25 then says "the host's part of such a commit fell from 394 ms to 140 ms".
The change description, at summary.md line 51, says the two came from different setups and do not compare, but the doc does not say so.
This is a comparison across a setup difference the text never names.

### [MEDIUM] The board entry's measurement of the whole commit and the hooks was not taken

**Location:** _lym/landing/summary.md:43

**Issue:** The Idea says to "Measure first where the time goes, step by step, the hooks apart from the broker", and that "its change description gives the figures before and after".
The figures cover only the host's open, facts, run and close.
The change description itself says they leave out the shim's steps, the hooks, the socket round trip and the broker's placement reads.
The before figure would need a build of the merge base, so the finding goes to the parent.

### [LOW] Three of the board entry's asks are not accounted for

**Location:** _lym/landing/summary.md:64

**Issue:** The change description gives a reason for each candidate it did not take, except for three asks of the entry:
- one git process for the commit;
- logging after the answer, since `logGitServed` is still deferred at handler.go:63;
- keeping the walk's answer until the worktree changes.

None of the three is built either.

### [LOW] A policy-refused commit's log line loses the reason

**Location:** internal/strandbroker/handler.go#logGitServed

**Issue:** Before, a commit under an unapproved policy was refused at open, inside `gitFacts`.
The error reached `servedOutcome`, which logged its text.
Now the refusal comes from the confined write-tree inside `RunHostGitOperation`, as `HostGitResult{ExitCode: 1}`, so the Warn line records only `1`.
The caller still gets the same refusal text, way forward and exit status 1, but two things differ: an admission refusal from `Decide` now comes before the policy refusal, and the shim prints the policy refusal without its `git: ` prefix.

## Assessment of the focus entries

- **Refusal path with the start check skipped.**
  For a commit, the only steps before the first confined run are reads: `readOwnBranch`, `readHeadFacts`, `ReadUnfinishedOperations` and `Decide`.
  None of them writes, and they ran unconfined before the change as well.
  The confined `write-tree` exits 125 under tenter's refusal, and `asRefusal` turns that into `HostGitRefusal`.
  For a stage, the confined `IgnoredPaths` or `IndexGitlinks` inside `ReadHostGitFacts` refuses first.
  Exit 125 is not the "none ignored" status 1, and `IndexGitlinks` runs even when the walk finds no subdirectory.
  A missing policy is still refused at open, by `ForHostGit`.
  The one difference is the check timeout: confined local git runs have no deadline, so the "run again once the machine is less busy" refusal is gone for stage and commit.
  The confined runs right after the old check were never bounded either, and the change description names the difference, so it is not a defect.
- **Writing the tree once.**
  `commitTree` keeps the guards of the former `Commit`: the commit-tree, and the compare-and-swap through `moveOwnRef` that returns `ErrRefMoved` with the branch unmoved.
  `HostGit.Commit` behaves as before for the merge flow, `hostmerge.go:468`.
  The empty-commit judgment now rests on the same tree that gets committed, so an index rewrite between two write-trees can no longer split them.
- **Tests.**
  Only the commit path is tested under an unapproved policy.
  The test would fail if the refusal stopped coming through `asRefusal`, because tenter's own output does not hold the `hostgitpolicy/grants.yaml` path.
  The stage path's refusal still runs through `asRefusal` at hostgitrequest.go:249 and 252.
  A broken refusal there loses no data, since a stage's confined runs refuse before it replaces the index, so the missing stage case meets none of the rubric's grounds for a test of its own.
- **Idea against the diff.** See F2 and F3.
- **Figures.** See F1.
  The step table, with open going from 130.4 ms to 0.1 ms and the run from 259.8 ms to 138.7 ms, shows the measurement went through the changed path.

## Rejected

- The scope lens's three separate LOW findings, on logging, one git process and the walk cache, are merged into F3, since one fix in the change description closes them all.
- The affected-set lens's served-log finding is merged into F4, the same defect the correctness lens raised.
