---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "In the code campaign a file changed through the shell belongs to the block that holds its package instead of rejecting it, because internal/shellguard/rows.go steers agents to move declarations with `lym quarry move`, a shell command. The text campaign and rename blocks follow the proposal."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "Made as proposed, with two additions. The package that implements a verb is told by a string literal in its code, since the lint has no other way to know it. A name starting with Err is exempt too, since scribe lets a docstring name the error of a failure its caller must tell apart."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "redo and --leave-out refuse as proposed, but the way out is one redo naming every area the block wrote in, not the operator's word alone, which would still leave the rename half undone. A gate after either verb follows from the cleared wave and from finish's new gate condition."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed-differently
    reason: "The proposed refusal alone would never end for a worker that was stopped or failed without a turn end, because the claim's process is the spawner's session and lives on. `settle --ended` covers that case, with a stated bound."
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
  - id: F21
    disposition: fixed
  - id: F22
    disposition: fixed-differently
    reason: "Neither proposed change is safe. A copy outside the tree loses the formatter config and crate edition that internal/sourceformat/doc.go says come from the repository, and writing other files back can overwrite an edit a worker makes meanwhile. The formatter instead skips a Rust file that declares a module kept in another file."
  - id: F23
    disposition: fixed
  - id: F24
    disposition: fixed
  - id: F25
    disposition: fixed-differently
    reason: "The proposed way forward, a role change before the task starts, cannot be taken from a refusal inside the started session. The record adds one that can: a skill of a plugin that is on, given to `start` or `set` as an argument."
  - id: F26
    disposition: fixed
  - id: F27
    disposition: fixed
  - id: F28
    disposition: fixed
  - id: F29
    disposition: fixed
  - id: F31
    disposition: fixed
  - id: F32
    disposition: fixed
  - id: F33
    disposition: fixed
  - id: F34
    disposition: fixed
  - id: F35
    disposition: fixed
  - id: F36
    disposition: fixed
  - id: F37
    disposition: fixed
  - id: F38
    disposition: fixed
  - id: F39
    disposition: fixed
---

# Fixer report, discussion round 1

Every finding this round owns is fixed.
F30 is a `decision` finding and is with the run's parent, so it has no entry.
`lym loom validate-discussion` passes on the edited files.
No code or test changed, so there was no gate run and no red check.

## What changed

All changes are in `_lym/discussion/decision-record.md` unless named otherwise.

- **F1:** D12 takes a pilot `test` block from a package whose `code` blocks are all pilot blocks, and D14 exempts pilot blocks from the wave order. A comparison run does not wait for `code` blocks either, since those stay pending there. The D14 criterion has the row.
- **F2, fixed differently:** D10 says which transcript calls count as reads and writes, how a shell change is judged per kind of block, and what stays unseen.
- **F3:** D15 raises the attempt when the current one has its report, and names shuttle's refusal of an existing output file.
- **F4:** D10 makes the git guard a row of `internal/shellguard`'s table, and the Constraints name `PATTERN-shell-guard-table`. That a Codex payload carries `agent_id` stays marked unverified.
- **F5, fixed differently:** D19 lists its exemptions, quotes scribe and has a Bound. The criterion covers the exemptions.
- **F6:** D16 has a merge that stops before its commit, with the crash rule.
- **F7:** D8 leaves out entries with `isApiErrorMessage`. I read one such transcript: model `<synthetic>`, no effort, Claude Code 2.1.334. In that file the error is one entry among 17 normal ones.
- **F8:** D8 rejects a worker that made an Agent call, for checkers too, and the criterion has the row.
- **F9:** D12's lapse list holds the spot-check numbers, and D5 has a Bound and the `run_settings` exception.
- **F10, fixed differently:** D13 and D17 refuse to undo a part of a rename or repair.
- **F11:** D13 clears the area's pass and D14 the wave's green, with both criteria rows.
- **F12:** D7 splits at 40 anchors per block, a setting, and D9 sizes a split file by the whole file.
- **F13:** D10 records a foreign write against the claim that holds the file. The D10 flow settles the offender first.
- **F14, fixed differently:** D10's `settle` refuses while the worker runs, with `--ended` for one that was stopped or failed.
- **F15:** D13 gives a repair block a claim and a refusal that names the holder.
- **F16:** a new verb `reopen` in D1 and D10, and D17's `--leave-out` takes effect when run.
- **F17:** D7 has separate orders, an end-of-file anchor and the recomputing, and D11 compares outside comments in sequence.
- **F18:** D3 limits what the coordinator may commit, and D17 keeps a settled file in scope. The limit stands in D3 alone, where the permission is.
- **F19:** D8 and the `PATTERN-stencil-ownership` constraint place the Skill-call text in the Claude engine package.
- **F20:** D15 says what a pause does to the coordinator, the leads and the workers, and what the coordinator does first afterwards.
- **F21:** D18 compares with the base text of every file the diff changes or deletes, for both rules.
- **F22, fixed differently:** D10 step 4 leaves out a Rust file that declares a module in another file.
- **F23:** D11's doc proof judges the change, and guards headings that other docs link to.
- **F24:** D11 has closed Python and TypeScript lists with the documentation they follow. Three entries are marked as listed without a page that confirms them.
- **F25, fixed differently:** D8 refuses a skill whose plugin is off, with a way forward from inside the session.
- **F26:** D15 separates the resume, which stays on its account, from shuttle's switch inside a run.
- **F27:** the Bash-call constraint quotes the documentation on background calls. The documentation does not say that the end of a call reaches the session. That rests on `<task-notification>` entries in this machine's transcripts, and the longest completed call I found among recent ones ran about four minutes.
- **F28:** the D8, D9 criterion names the hub `lyt`, the commands, the operator as the one who runs it, and where the figures go.
- **F29:** D14 renames through edits where `language.rename_tools` is empty.
- **F31:** D10 names the code-side trailer commit fabric gains.
- **F32:** D17's Bound names the format step after the pass.
- **F33:** D17 requires a green gate at `HEAD` and an answer to every raised item, and D14 has `raise --answer`.
- **F34:** D10's Bound covers a lead's own session.
- **F35:** D8 has the coordinator's spec name the standing subagent passage and say which one wins.
- **F36:** D18 has the Bound on `doc.go`.
- **F37:** the criterion names the command and a count per rule.
- **F38:** D19 has the gate's and the verb's texts name each rule's way forward.
- **F39:** the D11 criterion leaves out `none`, with a row of its own.

`_lym/discussion/support-log.md` records the round, the alternatives rejected here and the new default of 40 anchors.

## Self-check

Four forks ran and all four returned a report.
Every finding held.

- fix-consistency, MEDIUM, check 3 rejects what rename and repair blocks may write: fixed; D10 defines the block's files per kind of block.
- fix-consistency, MEDIUM, D15 does not know the `--leave-out` commit: fixed; the commit names its blocks and D15 reads it.
- fix-consistency, LOW, leaving out an area does not clear its wave's green: fixed in D14.
- fix-consistency, LOW, "its gate runs once" is stale: fixed in D14.
- fix-consistency, LOW, a lead call that ends early has no step: fixed in D15 and the constraint.
- fix-consistency, LOW, the 40 anchors missing from the assumptions and the ledger: fixed.
- fix-claims, MEDIUM, a lapsed approval does not stop the spot checks: fixed; `sample`, `verdict` and `finish` refuse too.
- fix-claims, MEDIUM, a pause leaves alone a lead whose turn has ended: fixed in D15.
- fix-claims, LOW, two criteria disagree on where a build of the change runs: fixed; only the trial's sessions are bound to the hub.
- fix-claims, LOW, the account switch needs the auto setting: fixed in D15.
- fix-claims, LOW, a released worker's later writes are not "unexplained": fixed in D10's Bound.
- fix-proposal, MEDIUM, a cleared wave can leave every lead idle: fixed; a held lead reports and ends.
- fix-proposal, MEDIUM, `refresh` can undo part of a rename: fixed; the request opens again.
- fix-proposal, MEDIUM, the TypeScript list catches ordinary comments: fixed; three forms count in block comments only.
- fix-way-forward, MEDIUM, `refresh` cannot abort a merge that has landed: fixed; it finishes that merge.
- fix-way-forward, MEDIUM, the way forward of `--leave-out` cannot be carried out: fixed; one `redo` over all the areas, then `--leave-out`.
- fix-way-forward, MEDIUM, `start`'s refusal has no usable way forward: fixed; `start` takes settings as arguments.
- fix-way-forward, MEDIUM, a stuck rename blocks `finish` for good: fixed; `reopen --drop`.
- fix-way-forward, LOW, `wave --green` outside a wave: fixed in D14.
- fix-way-forward, LOW, how the trial's session reaches the build: fixed; the criterion states the PATH and a check that shows it.

The fixes made after the self-check were not checked by a second fork pass.

## Disputed

None.

## Deferred, with reason

None.

## Handed to the parent

None.

## Rulings

None reached this round.
