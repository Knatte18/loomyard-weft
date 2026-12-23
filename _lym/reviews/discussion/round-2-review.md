---
verdict: APPROVED
findings:
  - id: R2-1
    severity: MEDIUM
    class: design
    carries: F2
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:246
    summary: "D10's completeness check still has no usable source for a rename block: its only stated file list is the whole campaign scope, and a rename tool run through the shell leaves no Read call for the files it changes"
    fix: "In D10, after the sentence that states a rename block's files for the ownership check, add what check 1 means for a rename block: its files there are the ones the block changed, as git shows them against HEAD at settle, and its last message lists those. State that check 1's requirement that every file was read does not apply to a rename block, since a rename tool changes files through a shell command, and that the gate D14 runs after the renames judges its result. In the sentence that the worker prompt requires Read for every file of the block, except a rename block in the same way."
  - id: R2-2
    severity: LOW
    class: design
    carries: F32
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:527
    summary: "D17's Bound says the row's format step may commit only whitespace changes after the pass, but the same step first removes unused imports where gate.unused_imports.remove is true, which changes code"
    fix: "In D17's Bound, replace the two sentences on the format step. State that the Sampler-Session row still runs lym's format step after the pass, which formats the files the campaign changed and, where the hub's `gate.unused_imports.remove` is true, first removes unused imports from them. State that a formatter keeps behavior, that an import removal is a code change checked by one build and no test run, that in a text campaign both fall outside the proof of D11, and that Finalize's gate judges the result."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: open
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
  - id: F17
    status: resolved
  - id: F18
    status: resolved
  - id: F19
    status: resolved
  - id: F20
    status: resolved
  - id: F21
    status: resolved
  - id: F22
    status: resolved
  - id: F23
    status: resolved
  - id: F24
    status: resolved
  - id: F25
    status: resolved
  - id: F26
    status: resolved
  - id: F27
    status: resolved
  - id: F28
    status: resolved
  - id: F29
    status: resolved
  - id: F30
    status: resolved
    answer: "Settled by the added entry \"Added after Discussion (arbiter, 2026-12-23): The scribe skills of 2026-12-22 are not the awaited ones; the two lint findings are checked again before they are built\"."
  - id: F31
    status: resolved
  - id: F32
    status: open
  - id: F33
    status: resolved
  - id: F34
    status: resolved
  - id: F35
    status: resolved
  - id: F36
    status: resolved
  - id: F37
    status: resolved
  - id: F38
    status: resolved
  - id: F39
    status: resolved
---

# Discussion review, round 2

Two findings of round 1 are carried, and the rest are resolved.
No defect found this round is BLOCKING.
The round is incremental, so a new defect below BLOCKING is no finding.
Those defects stand under `## Rejected`, where the reason says whether the defect is real.

### [MEDIUM] A rename block has no usable completeness check

**Location:** `_lym/discussion/decision-record.md:246`

**Issue:** Check 1 asks that the last message lists every file of the block and that every file was read.
The record gives a rename block one file set, every file of the campaign's scope, and gives it for the ownership check.
Taken literally, the worker reads and lists the whole scope.
With `language.rename_tools` the changes come from a shell command, which D10 counts as neither a read nor a write.
A correct rename can therefore be rejected twice and get stuck, and `finish` then passes only once it is dropped.
Round 1's F2 named rename tools as one of the things that defeat the check.
The fix settled who owns the changed files, but not the read requirement.

### [LOW] The format step after the pass can change code

**Location:** `_lym/discussion/decision-record.md:527`

**Issue:** `internal/loomcli/formatstep.go` runs the import removal ahead of the formatting whenever `gate.unused_imports.remove` is true.
`internal/unusedimports/doc.go` says of it: "A removal is a lint fix, not formatting: it changes code, and a wrong one breaks the build."
The `dotnet` row of `internal/langtable/languages.yaml` names an import remover, so a text campaign in such a hub can land a code change that its proof never saw.
Finalize's gate still judges the result, so the defect is the false statement in the Bound.

## Focus verdicts

- **Settle and claim protocol:** the shell, subagent, API error, still-running and foreign-write cases each have a stated source and hold in either settle order.
  The rename block does not; it is the first finding.
- **Reopening and restoring:** the lead's attempt, the area's pass, the wave's green and the refusal of a half-undone rename are stated.
  Gaps below BLOCKING remain and are listed under `## Rejected`.
- **Anchors, sizing and proofs:** anchors are recomputed after each accepted block, a split file has a size, and the proofs judge the change.
- **Git guard and PATTERN entries:** the guard is a row of the shell guard table on a switch that only a lead's launch sets.
  Rows already combine patterns by AND, and `webster-fork-deny` already matches `agent_id` that way.
  The skill text stands in the Claude engine package, and the fabric changes stay in `internal/fabricengine`.
  I found no PATTERN violation.
- **Lint rules:** names from the signature, own verbs, `Err` names and moved text are exempt, and each finding names its way forward.
- **Tool facts and trial:** the background call, the resume account and the coordinator's plugins carry an observed result or a source.
  The trial names its hub, its commands and the operator as its actor.

## Rejected

Real, but new and below BLOCKING, which an incremental round does not take as findings:

- **The added entry's edits are not made** (`interactions` I8, `walkthrough` W6): the open risk at line 650 still asks the answered question,
  D18 and D19 still say "Scribe 1.1.0" where the entry wants commit 9b33f03 named, and `support-log.md:135` still reads open.
  The entry stands in the same record and answers the question, so the plan writer is not misled.
  The edits are still owed, since the entry prescribes them.
- **`redo` states no refusal while a named area has a live claim or lead** (`bound-breaker` F1): `--leave-out` states one.
  The lost work is uncommitted and is done again.
- **`redo` does not say that anchors are recomputed** (`interactions` I1): D7 names only `settle` and `refresh`.
- **`redo --pilot` does not reopen settled non-pilot blocks of the same files** (`interactions` I3): it needs a second pilot after other blocks have settled.
- **A crash between a `redo` commit and the state write keeps the area's old pass and the wave's green** (`interactions` I2): the window is narrow.
- **`refresh` reopens a left-out area** (`interactions` I5, `walkthrough` W4): leaving the area out again gets past it.
- **`refresh` does not remove a file the rewrite created in a package it resets** (`walkthrough` W3): the wave's gate shows the duplicate declarations.
- **A rename `refresh` undid in part waits until after the last wave** (`interactions` I4): the gate is red until then, and repair blocks can carry it.
- **`repair` is missing from what a lapsed approval stops** (`interactions` I6, `bound-breaker` F4): D5's Bound claims more than D12 lists.
- **`repair` can take a claim while a merge stands open** (`bound-breaker` F10): `settle --ended` gets out of it.
- **A lead that reports while no `lead` call waits on it stays live and stops `finish`** (`bound-breaker` F9): its pane can be ended by hand.
- **`settle` can meet a transcript not yet flushed** (`bound-breaker` F2): running it again settles the block, though the refusal does not say so.
- **One claim token can stand in two transcripts** (`bound-breaker` F3): it needs a spawner that sends a printed call twice.
- **A file the grammar cannot parse makes its block stuck** (`bound-breaker` F6): the area can be left out.
- **`settle` lints every file changed so far under the lock** (`walkthrough` W2): the cost is plausible from `lintChanges`, but not measured.
- **`--slug` without `--campaign` names two tasks** (`walkthrough` W5).
- **`--leave-out`'s Bound does not mention a later rename** (`interactions` I7).
- **The pilot's few blocks make the 90th percentile the largest value** (`bound-breaker` F7): each later `divide` corrects it.
- **Any Read call counts as reading a file** (`bound-breaker` F8): the spot checks cover the rest.
- **The exemption for a renamed declaration does not say how the base block is found** (`bound-breaker` F11).
- **A repository package that shares a standard-library name is flagged** (`bound-breaker` F12): the added entry has the exemption list checked again before the build.

Not established:

- **The formatter can change code tokens and fail the proof** (`bound-breaker` F5): the fork ran neither formatter and says the claim rests on general knowledge.
