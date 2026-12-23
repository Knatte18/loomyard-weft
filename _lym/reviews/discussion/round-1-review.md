---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:263
    summary: "The code campaign's pilot can deadlock before approval: next hands out pilot blocks only, while D7 holds a package's test blocks until its code blocks settle and D14 holds blocks of later waves"
    fix: "In D12, state that the pilot takes each of its test blocks from a package whose code blocks are all pilot blocks too, adding those code blocks to the pilot, and that pilot blocks are exempt from D14's wave order. Add the exemption to D14's sentence on next, and let the D14 criterion's existing tier0 row also hand out a pilot block of a later wave."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:207
    summary: "D10's checks that every file was read and that the worker wrote only its own files have no stated source, and shell reads and writes, rename tools included, defeat both"
    fix: "In D10, state which transcript calls count: a read is a Read call, a write is an Edit or Write call, and the worker prompt requires those tools for the block's files. State what settle does with a file changed through the shell: for a rename block, which runs with nothing else claimed, every dirty file of the campaign's scope belongs to the block; for any other block a changed file of its own with no Edit or Write call rejects the block. Add to the Bound what stays unseen: a shell write into a file another live block holds. State the observed evidence: Claude's audit takes write paths only from Write, Edit and NotebookEdit calls and keeps Bash commands as raw text."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:348
    summary: "After a lead has written its closing report, lead on the same area is refused, since only redo raises the attempt that names the output file; D16 step 3 depends on this path"
    fix: "In D15, replace the attempt rule: a continuation of a lead that has not reported keeps the attempt, and lead on an area whose current attempt has its report raises the attempt and starts a fresh lead, whether refresh, a later rejection or redo reopened the work. Name the fact it rests on: shuttle's spec check refuses an output file that already exists."
  - id: F4
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:444
    summary: "D10's git guard is a guard on shell commands kept outside internal/shellguard's table, which PATTERN-shell-guard-table forbids, and the record neither names that entry nor declares a change to it"
    fix: "In D10 and the PATTERN-engine-parity constraint, make the guard a row of internal/shellguard's table, on a switch that only a lead's launch sets, rendered by every engine. A row's patterns already combine by AND over the hook payload, so one pattern matches the subagent's agent_id key and another the git write. Drop the words that key the guard to Claude as the fork guard is, and add a PATTERN-shell-guard-table constraint line. Whether Codex's payload carries a subagent key is unverified; the lead never starts there."
  - id: F5
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:409
    summary: "D19 rests on a false reading of scribe 1.1.0 and would block correct comments in every Go run: names from the function's own signature, a package's own verbs, and ordinary words in backticks"
    fix: "In D19, exempt what scribe allows and what cannot be told without judgment. A `<package>.<Exported name>` that stands in the signature of the declaration the comment documents is no finding. A program verb is no finding in the package that implements it, not only in the package that builds the program. Drop the bullet on a bare backticked package name, since `state`, `lock` and `pattern` are also subcommand and file words. Correct the rationale to quote scribe's list of names a docstring may use, and add the signature name and the own verb to the rows the D18, D19 criterion lists."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:361
    summary: "The merge that lym fabric merge-in uses commits a clean merge at once with its own message, so refresh cannot put in the parent's versions or name the reopened blocks in the merge commit"
    fix: "In D16 step 2, state that fabric gains a merge that stops before its commit, so refresh writes the parent's versions of the campaign files and concludes with a message naming the reopened blocks. State the crash rule: a merge left open is aborted by the next refresh, and no block reads as reopened before the commit."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:165
    summary: "D8 requires the block's model and effort on every assistant message, but Claude Code records an API error as an assistant entry with model <synthetic> and no effort, so a worker that recovered from one is rejected"
    fix: "In D8's first two bullets, except an assistant entry that carries isApiErrorMessage, and state the observed shape: model `<synthetic>`, no effort, seen in this machine's subagent transcripts from Claude Code 2.1.334. Add an accepted transcript with such an entry to the D8 table test's rows."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:163
    summary: "A worker can hand its files to a nested subagent, and settle reads only the worker's own transcript, so text written without skills or at another effort is accepted"
    fix: "In D8, add a check: settle rejects a block whose worker made an Agent call, and the worker prompt forbids it. Say the same of verdict and its checkers. The worker's transcript shows the call, as Claude's audit already counts Agent calls per subagent. Add a rejecting row to the D8 table test."
  - id: F9
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:277
    summary: "lym rewrite set can weaken the spot-check share or error limit after approval with no lapse and no stated bound, and D5 says run_settings can change defaults that the Constraints make Guard keys"
    fix: "In D12, add the sampling shares, the least number of blocks and the error limit to the changes that lapse an approval. In D5, give set a Bound that says which keys it opens during the run and that these lapse the approval, and state that a task's run_settings cannot set the spot-check numbers, as the PATTERN-config-layers constraint says."
  - id: F10
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:303
    summary: "redo and finish --leave-out put an area back to its base and so also undo renames and repairs that blocks of other areas wrote there, which can leave a tree that does not build"
    fix: "In D13 and D17, state that redo and --leave-out refuse an area that a rename or repair block of another area has written in after its base, naming that block, unless the operator's word also reopens it. Extend both Bounds to say so, and require a green gate after either verb in the code campaign."
  - id: F11
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:366
    summary: "Nothing says that reopening an area's blocks voids its passed spot check or its wave's recorded green, so finish and next can accept work that was never sampled or gated"
    fix: "In D13 and D14, state that any step that reopens a block, refresh and redo included, clears the area's pass and the green of its wave, so the area is sampled again and the wave gated again. Add the clearing to the D13 and D14 tier0 rows."
  - id: F12
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:190
    summary: "An oversized file's anchors may be split over several blocks, but D9 sizes every such block by the whole file's bytes, so no split ever meets the target and none has a size"
    fix: "In D7 and D9, give a split file a rule of its own: state how many anchors one block takes, and that its predicted peak is that of the whole file. State what happens when the whole file alone passes the kind's target, such as handing its short docstrings to the docstring_long kind's model."
  - id: F13
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:221
    summary: "A write into another block's file is missed when the offender settles first, since its claim is then gone and the victim's check reads only other live claims"
    fix: "In D10, state that a settle which finds a write into a file another claim holds records it against that claim's block, and that check 3 reads that record as well as the live claims, so the victim is rejected whatever the order. Extend the D10 flow's existing foreign-write case to settle the offender first."
  - id: F14
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:204
    summary: "settle run while its worker is still working fails completeness, puts the files back and frees the block for a second worker while the first still edits"
    fix: "In D10, state that settle refuses, with no restore and no rejection counted, while the worker's transcript shows no turn end and the claim's process lives, naming the wait for the completion message as the way forward."
  - id: F15
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:299
    summary: "repair prints its own Agent call and may write files in any area, but nothing says it takes a claim or refuses a file another live block holds"
    fix: "In D13, state that a repair block takes a claim under the rewrite's lock by the rules of D7, and that repair refuses, naming the holder, while another claim holds one of its files or, in the code campaign, a file of the same package."
  - id: F16
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:218
    summary: "No verb acts on one stuck block, and leaving out an area is a flag of finish, so a block rejected twice holds its area's spot check and every later wave"
    fix: "In D10, name the verb by which the coordinator reopens one stuck block, with its bound, such as one more attempt on the operator's word or a move to the kind's stronger model. In D17, state that --leave-out takes effect when it is run, also while finish itself does not yet pass, so D14's wave can close."
  - id: F17
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:146
    summary: "A comment's anchor holds its order at a token, so adding, deleting or moving a comment there shifts the other comments' anchors, and a comment at the end of a file has no anchor"
    fix: "In D7, give own-line and end-of-line comments separate orders at a token, define the anchor of a comment after the last token, and state that settle recomputes the anchors of the file's pending blocks after each accepted block. In D11, state that comments outside the block are compared in sequence, not by an order the block's own edits shift. Correct the rationale that an anchor holds because the code does not change."
  - id: F18
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:383
    summary: "Steps the record allows can leave finish with no way to pass: a committed unexplained file outside the scope, or an exclude pattern set after a file has settled"
    fix: "In D3 and D10, limit the coordinator's commit of an unexplained file to one inside the campaign's scope that passes the campaign's proof, and have it restore any other. In D17, state that a settled file counts as in scope whatever pattern is set later."
  - id: F19
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:440
    summary: "Worker and checker prompts are stencils that name Skill calls, but the existing test over shipped stencils refuses any mention of the Skill tool or a skill load, and the record does not say where the text lives"
    fix: "In the PATTERN-stencil-ownership constraint and D8, state that the stencils hold a marker only, and that the Skill-call text is Go wording in the Claude engine package, filled in at render time, as the subagent passage is today. Name the test that otherwise fails, TestStencils_NoSkillLoadInstructions."
  - id: F20
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:346
    summary: "A hub pause stops the coordinator's session and with it its lead calls while the leads' panes may live on, and the record says neither what a pause does to leads nor how the coordinator picks them up"
    fix: "In D15, state what a covered pause does to the leads, and that the coordinator's first step after any resume is lym rewrite status, then lead for each area it lists as open. State whether that call waits on a live lead or stops and resumes it, and what its running workers lose."
  - id: F21
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:400
    summary: "The lint compares a file with its own base side only, so code moved unchanged into a new file has all its long blocks and package names flagged, though D18 reads as if unchanged text were exempt"
    fix: "In D18 and D19, state that a block or line is unchanged when it stands in the base text of any file the diff changes, not only of its own file. Add a moved, unchanged long block to the rows of the D18, D19 criterion."
  - id: F22
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:211
    summary: "A formatter can rewrite files beyond the block's, as rustfmt does with the modules a file declares, while other workers have unsaved work in them"
    fix: "In D10 step 4, state that the formatter runs on a copy of the block's files outside the worktree's source tree, or that settle compares every other claimed file before and after and writes its bytes back. State which one, and that no other file changes."
  - id: F23
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:252
    summary: "The doc-file proof rejects a file for a link that was already dead and passes a renamed heading that breaks other files' links to it"
    fix: "In D11, state the proof over the change: a relative link that resolved before still resolves, and a link the block added resolves. Add that a heading another tracked doc links to keeps its anchor."
  - id: F24
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:240
    summary: "The compared-as-code table is open-ended for Python and leaves out comments that run or steer tools, Python doctests among them, while Rust's doc tests are covered"
    fix: "In D11's table, replace the open phrase in the python row with a closed list and add doctest examples in docstrings. In the typescript row, add the docblock and inline pragmas the hub's tools read. Extend the Bound to say that a tool comment outside the lists is not seen and is left to the gate. Which TypeScript pragmas exist is from general knowledge, not from a file of this repository, so settle that list from the tools' documentation and cite it."
  - id: F25
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:172
    summary: "The coordinator's plugins are fixed when the sampler session starts, so a kind's skill from another plugin can be loaded by a lead's workers but by no pilot or repair worker"
    fix: "In D8, state that start and set refuse a kind's skill whose plugin the coordinator's session does not have on, and name the way forward, a change of the sampler role's skills by the hub orch or the operator from the prime before the task starts."
  - id: F26
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:347
    summary: "D15 claims a lead resumes on another account with no evidence, while a resume of a recorded run stays on the account its run directory records"
    fix: "In D15, state the two paths with their evidence: shuttle's account relaunch moves a running lead to another account after a usage limit, and a later resume by lead stays on the account the run directory records while that number is registered. Say what the coordinator does when that account is spent, or name the change to shuttle that lets the resume pick another account."
  - id: F27
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:450
    summary: "The lead runs for up to 12 hours as a background Bash call, but the record pins only the foreground limit and not how long a background call lives or that its end reaches the coordinator"
    fix: "In the Bash-call constraint, state Claude Code's behavior for a background Bash call: whether a time limit applies, what ends it, and that its completion message starts the coordinator's next turn. Name the documentation page or a recorded command with its output and version. I found no such pin in the repository; the Claude engine's background-command block tells sessions to use the pattern but states no limit."
  - id: F28
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:496
    summary: "The live sandbox trial names no hub, no command and no one who runs it, though it starts paid sessions with a build of the change and files a task, which a run's agent may do only in a listed sandbox hub"
    fix: "In the D8, D9 criterion, name the sandbox hub as one of those creel.sandbox_hubs lists, which on this hub are lyt, cs and sbone, the commands from lym rewrite file to lym rewrite status, and who runs them. State that a build of the change runs only in that hub. If the operator must take part, say so, and say where the figures are recorded for the change description."
  - id: F29
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:321
    summary: "Rename blocks run with the hub's language.rename_tools, which is empty on loomyard, the first intended user, and the record does not say what happens then"
    fix: "In D14, state the case of an empty language.rename_tools: either the block renames through edits, with the gate as its check, or lym rewrite repair refuses the rename and names the setting for the hub orch or the operator to apply from the prime worktree. Choose one."
  - id: F30
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/discussion/decision-record.md:462
    summary: "The board entry says the new scribe skills have not landed, but scribe's main branch has held the WHAT-not-HOW and no-other-package rules since 2026-12-22, so only the run's parent can say whether 1.1.0 is the awaited version"
    fix: "The parent answers whether scribe 1.1.0, installed at commit 88c0c9c2 and matching the rules landed on scribe's main on 2026-12-22, is the version the entry waits for. If yes, drop the open risk and keep D18 and D19 checked against it. If no, name the version D18's limits and D19's rule must be checked against."
  - id: F31
    severity: LOW
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:215
    summary: "Fabric's commit with trailers puts them on the records commit and none on the code commit, while D10 and D15 need a trailer, and an empty commit, on the code branch"
    fix: "In D10, state that fabric gains a code-side commit by path that carries trailers and may be empty, since its existing trailer commit writes them on the records side only."
  - id: F32
    severity: LOW
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:383
    summary: "The Sampler-Session row runs lym's format step once it is Done, so files settle left unformatted in a text campaign are rewritten and committed after finish has passed"
    fix: "In D17's Bound, state that the row's format step may still commit whitespace changes to files the campaign changed after the pass, that a formatter keeps behavior, and that Finalize's gate judges the result."
  - id: F33
    severity: LOW
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:382
    summary: "finish checks neither that the last gate was green nor that every raised rename request or doubt was answered"
    fix: "In D17, add two conditions: a green gate recorded after the last commit, and no raised item without a recorded answer. Say that the first rests on the coordinator's word, as wave --green does."
  - id: F34
    severity: LOW
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:228
    summary: "D10's Bound names only the coordinator's own workers as outside the git guard, but the guard acts inside subagents alone, so a lead's own session is unguarded too"
    fix: "In D10's Bound, add that a lead's own main session is not covered either, and that its stencil forbids git commands that write."
  - id: F35
    severity: LOW
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:161
    summary: "The coordinator's launch keeps the standing sentence that sets a subagent's effort by model, which contradicts a kind set to another effort"
    fix: "In D8, state that the coordinator's spec names the standing subagent passage and says the printed Agent call wins over it for a rewrite's workers and checkers."
  - id: F36
    severity: LOW
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:398
    summary: "123 of loomyard's 225 doc.go files already have more than 40 comment lines, so one added line in most of them is refused in any Go run, and D18 states neither that effect nor the way forward"
    fix: "In D18, add a Bound: a doc.go over the limit takes no net growth until it is cut, and the finding's way forward is to cut the block or move how the parts work into a design doc."
  - id: F37
    severity: LOW
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:498
    summary: "The count of new findings over loomyard's tree names no command and no evidence that it reaches the two new rules"
    fix: "In the criterion, name the command, a build of the change running `lym loom lint-comments --base 4b825dc642cb6eb9a060e54bf8d69288fbee4904`, git's empty tree, which makes every line new. State the count per rule name in the output, which shows that both rules ran."
  - id: F38
    severity: LOW
    class: consistency
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:418
    summary: "The gate's and the verb's messages describe every comment finding as a wrapped or over-long line, which is the wrong way forward for the two new rules"
    fix: "In D19's last paragraph, add that the gate's findings text and the lint-comments verb's error and help name each rule's own way forward, the two new ones included."
  - id: F39
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:482
    summary: "The D11 criterion has every language kind pass a comment-only change, but the none kind refuses every source file"
    fix: "In the D11 criterion, write every language kind but none, and add that none refuses a source file."
---

# Discussion review, round 1

The design covers the board entry's points, but five defects block it.
Three stop a campaign on its ordinary path: the pilot, the settle checks and a second lead on an area.
One breaks a PATTERN entry, and one would block correct comments in every Go run.

Bare line numbers below are in `_lym/discussion/decision-record.md`.

### [BLOCKING] F1 — The code campaign's pilot can deadlock

**Location:** `_lym/discussion/decision-record.md:263`

**Issue:** Before approval `next` hands out pilot blocks only (276).
D7 makes a package's `test` blocks wait for its `code` blocks (145), and D14 holds blocks of a later wave until the gate is recorded (319).
A pilot `test` block in a package with non-pilot `code` blocks is therefore never handed out, and pilot blocks "spread over the tree" fall in later waves.
Raised by the interactions and walkthrough lenses.

### [BLOCKING] F2 — Shell reads and writes defeat D10's checks

**Location:** `_lym/discussion/decision-record.md:207`

**Issue:** D10 rests on which files a worker read and wrote, and does not say how the transcript shows it.
`auditForkTranscript` in `internal/shuttleengine/claudeengine/audit.go` takes write paths from Write, Edit and NotebookEdit only and keeps Bash commands as raw text.
This worktree's subagent transcripts hold 153 Bash calls and 1 Read call.
A worker that reads through the shell fails completeness, and a rename tool's output reads as unexplained dirty files, so the rename blocks of D14 cannot settle.
Raised by the bound-breaker and walkthrough lenses.

### [BLOCKING] F3 — A second lead on a reported area is refused

**Location:** `_lym/discussion/decision-record.md:348`

**Issue:** The output file's name holds the area and attempt, and only `redo` raises the attempt.
Shuttle refuses a spec whose output file exists (`internal/shuttleengine/spec.go:269`).
After `refresh` reopens an area whose lead has reported, which D16 step 3 prescribes, `lead` cannot start.
The only way left is `redo`, which discards the whole area.
Raised by all four lenses.

### [BLOCKING] F4 — The git guard sits outside the shell guard table

**Location:** `_lym/discussion/decision-record.md:444`

**Issue:** `PATTERN-shell-guard-table` reads: "Guarding a shell command or building a pane-shell string: only `internal/shellguard`'s table, every engine rendering every row".
D10 adds a guard on git commands, and the constraint keys it to Claude "as the fork guard is", which lives in the Claude engine's own list.
The record neither names the entry nor declares a change to it.
The fork guard is an existing exception, not a rule that admits another.

### [BLOCKING] F5 — D19 flags comments scribe allows

**Location:** `_lym/discussion/decision-record.md:409`

**Issue:** Scribe 1.1.0's `code-quality` lets a docstring use the names "in its signature", so a docstring that names a parameter type of another package follows the rule and would still block the gate.
Only the package that builds the program is exempt, so `internal/loomcli/doc.go:351`, which documents that package's own verb, would be a finding once edited.
A bare backticked package name is no qualified form, and `state`, `lock` and `pattern` are also ordinary words there.
In the last 200 non-merge commits that touch Go files, 65 of the 198 that add comment lines add one with a `<package>.<Exported>` form.
That count does not separate allowed uses from forbidden ones.
Also raised by the bound-breaker and walkthrough lenses.

### [MEDIUM] F6 — The named merge commits before `refresh` can act

**Location:** `_lym/discussion/decision-record.md:361`

**Issue:** `MergeIn` (`internal/fabricengine/merge.go:57`) takes only a source and commits a clean merge at once.
The parent's versions and the list of reopened blocks would need a second commit.
A crash between the two leaves mixed files whose blocks still read as settled.
Raised by three lenses.

### [MEDIUM] F7 — An API error rejects a good worker

**Location:** `_lym/discussion/decision-record.md:165`

**Issue:** I read subagent transcripts in which a usage-limit error stands as an assistant entry with model `<synthetic>` and no effort, and the subagent then continues on its own model.
D8's "every assistant message" rejects such a worker, and two rejections make its block stuck.
Raised by the walkthrough and bound-breaker lenses.

### [MEDIUM] F8 — Nested subagents escape the skill check

**Location:** `_lym/discussion/decision-record.md:163`

**Issue:** D4 notes that workers are the first of three nesting levels.
A worker that hands files to a subagent of its own passes `settle` on its own transcript alone.
The entry calls it essential that every agent loads the skills.

### [MEDIUM] F9 — The spot-check limits can be loosened after approval

**Location:** `_lym/discussion/decision-record.md:277`

**Issue:** The spot checks replace Code-Review, and the Constraints make their numbers Guard keys.
`lym rewrite set` changes them during the run, and the lapse list omits them.
D5 also says a task's `run_settings` can change the defaults, which the constraint denies for these keys.
Raised by the bound-breaker and interactions lenses.

### [MEDIUM] F10 — Putting an area back undoes other areas' work in it

**Location:** `_lym/discussion/decision-record.md:303`

**Issue:** Rename and repair blocks may write in any area (301, 323).
A later `redo` or `--leave-out` restores the old name in one area while the others keep the new one.
Neither Bound mentions it, and only Finalize's gate would show the broken build.

### [MEDIUM] F11 — A reopened area keeps its pass and its wave's green

**Location:** `_lym/discussion/decision-record.md:366`

**Issue:** `refresh` and `redo` replace files in areas already sampled and in waves already gated.
No decision clears either record, so D17's "every area has passed its check" can hold for text no checker saw.

### [MEDIUM] F12 — A split file has no block size

**Location:** `_lym/discussion/decision-record.md:190`

**Issue:** D7 lets several blocks share an oversized file's anchors, while D9 counts the whole file's bytes for each of them.
Every part then has the same prediction as the unsplit file, so the 75,000 target cannot be met and the number of parts is undefined.
Raised by the walkthrough and interactions lenses.

### [MEDIUM] F13 — A foreign write is missed when the offender settles first

**Location:** `_lym/discussion/decision-record.md:221`

**Issue:** D10 promises that the block whose file was written "is rejected at its own settle".
Its check 3 reads only other live claims, and a rejected offender's claim has ended.
In the code campaign no proof catches the foreign edit.
Raised by the interactions and bound-breaker lenses.

### [MEDIUM] F14 — `settle` on a running worker frees its files

**Location:** `_lym/discussion/decision-record.md:204`

**Issue:** Nothing stops `settle` before the worker has ended.
It fails completeness, restores the files and makes the block pending, so a second worker can start in files the first still edits.

### [MEDIUM] F15 — Repair blocks have no stated claim

**Location:** `_lym/discussion/decision-record.md:299`

**Issue:** `repair` prints its Agent call itself and does not go through `next`, where D7's claim rules stand.
Only rename blocks are said to run with nothing else claimed.
The declared PATTERN entry says "one claim per file".

### [MEDIUM] F16 — A stuck block has no way out short of its area

**Location:** `_lym/discussion/decision-record.md:218`

**Issue:** "The coordinator decides", but `repair`, `redo` and `--leave-out` do not reopen or drop a single stuck block.
It holds the area's sample and, in the code campaign, every later wave.
Leaving an area out is a flag of `finish`, which does not pass mid-run.
Raised by the walkthrough and interactions lenses.

### [MEDIUM] F17 — Anchors shift when comments at a token change

**Location:** `_lym/discussion/decision-record.md:146`

**Issue:** An anchor is a token index plus the comment's order there.
A new docstring above `func f() { // note` moves the note from order 0 to 1, so the proof rejects correct work or the next block addresses the wrong comment.
A comment after the last token has no anchor.
Raised by the walkthrough and interactions lenses.

### [MEDIUM] F18 — Allowed steps can make `finish` unpassable

**Location:** `_lym/discussion/decision-record.md:383`

**Issue:** The coordinator may commit an unexplained file on the operator's word (65), and patterns may change after files have settled (107).
`finish` then fails on a changed file outside the scope, and no verb removes a file that belongs to no area.

### [MEDIUM] F19 — The Skill-call text has no stated home

**Location:** `_lym/discussion/decision-record.md:440`

**Issue:** D3 gives workers and checkers stencils, and D8 has their prompts open with Skill calls.
`TestStencils_NoSkillLoadInstructions` in `contracts/stencils/roleskills_test.go` fails for any shipped stencil that does so, with no exemption for subagents.
The constraint asserts the exemption without saying where the wording lives.

### [MEDIUM] F20 — A pause is not covered

**Location:** `_lym/discussion/decision-record.md:346`

**Issue:** On a covered pause the Sampler-Session row stops the coordinator's strand and later resumes it (`internal/loomshed/samplersession.go`, `wake`).
Its `lead` calls end with it, so no completion message for a lead arrives after the resume.
The record tells the coordinator nothing about that state.

### [MEDIUM] F21 — Moved code counts as new comments

**Location:** `_lym/discussion/decision-record.md:400`

**Issue:** `internal/commentlint/diff.go` gives a new file an empty base text.
Splitting a file, which `PATTERN-file-length` asks for, flags every unchanged long block and package name that moved.
Raised by the existing-paths and bound-breaker lenses.

### [MEDIUM] F22 — The formatter can reach other workers' files

**Location:** `_lym/discussion/decision-record.md:211`

**Issue:** `internal/sourceformat/doc.go` says a module rustfmt follows from a file it was given is rewritten too, and that its own step puts such files back only on a clean worktree.
Here other workers' files are dirty, so neither leaving nor restoring them is safe.

### [MEDIUM] F23 — The doc proof judges the file, not the change

**Location:** `_lym/discussion/decision-record.md:252`

**Issue:** A link that was dead before the rewrite fails the proof whatever the worker does.
A renamed heading passes while links to it from other files break.
Raised by the bound-breaker and walkthrough lenses.

### [MEDIUM] F24 — The compared-as-code table is incomplete

**Location:** `_lym/discussion/decision-record.md:240`

**Issue:** The python row ends in "and similar tool comments", which no test can check for completeness.
Doctest examples in Python docstrings run as tests, as the Rust code blocks the table lists do.
The Bound names only code that reads its own docstrings.

### [MEDIUM] F25 — The coordinator may lack a kind's plugin

**Location:** `_lym/discussion/decision-record.md:172`

**Issue:** `resolveSessionScope` in `internal/shuttleengine/claudeengine/scope.go` turns a plugin on only in a session that preloads one of its skills.
D8 handles that for leads.
The coordinator starts before the kinds' skills are chosen, and it spawns the pilot and repair workers.

### [MEDIUM] F26 — Resuming on another account is unproven

**Location:** `_lym/discussion/decision-record.md:347`

**Issue:** `resumeConfigDir` in `internal/shuttleengine/claudeengine/resume.go` says "the resume stays on that account" when the run directory records a registered one.
Shuttle does move a running session after a usage limit (`internal/shuttleengine/accountrelaunch.go`), which is another path than the resume D15 describes.

### [MEDIUM] F27 — A background call's lifetime is not pinned

**Location:** `_lym/discussion/decision-record.md:450`

**Issue:** Leads run up to 12 hours as background Bash calls.
The record states only that a foreground call lasts at most an hour.
The rubric asks for the observed result and its pin for such a tool fact.

### [MEDIUM] F28 — The live trial has no hub, command or actor

**Location:** `_lym/discussion/decision-record.md:496`

**Issue:** The trial files a rewrite task and starts Haiku and Sonnet workers with a build of the change.
A run's agent may create a task only in a hub `creel.sandbox_hubs` lists.
The criterion does not say where the trial runs, with which commands or who drives the interactive session.

### [MEDIUM] F29 — Renames with no rename tool

**Location:** `_lym/discussion/decision-record.md:321`

**Issue:** `lym config language --resolved` prints `rename_tools: []` on this hub, and loomyard is the first repository to be rewritten.
D14 has rename blocks use that setting and does not cover the empty case.

### [MEDIUM] F30 — Whether scribe 1.1.0 is the awaited version

**Location:** `_lym/discussion/decision-record.md:462`

**Issue:** The entry says the new skills "are not landed yet".
Scribe's main branch holds "Docstrings say WHAT, not HOW; rules on file names and function length" and "Comments name no callers, and a lint may point at long functions", both of 2026-12-22, and the installed 1.1.0 carries those rules.
The entry looks outdated by landed work, which only the run's parent can settle.
No board note titled `Decision for repo-rewrite:` answers it.

### [LOW] F31 — The trailer commit exists only on the records side

**Location:** `_lym/discussion/decision-record.md:215`

**Issue:** `CommitWithTrailers` in `internal/fabricengine/commit.go` says of its trailers that "the warp commit has none".
D15 reads a block as settled from a trailer on the code branch.

### [LOW] F32 — A format step runs after `finish`

**Location:** `_lym/discussion/decision-record.md:383`

**Issue:** `internal/shedrecipe/entries_samplersession.go:56` wraps the row in lym's format step, which formats and commits the files the branch changed.
In a text campaign that includes the files D10 step 4 leaves unformatted.
A formatter keeps behavior, so the risk is a diff the record does not mention.

### [LOW] F33 — `finish` ignores the last gate and open requests

**Location:** `_lym/discussion/decision-record.md:382`

**Issue:** D14 asks for a gate after the renames and before a text campaign's `finish`, and for an answer to each raised item.
D17's conditions name neither.

### [LOW] F34 — The lead's own session is unguarded

**Location:** `_lym/discussion/decision-record.md:228`

**Issue:** The guard refuses git writes "inside its subagents" (225).
The Bound names only the coordinator's workers as uncovered.

### [LOW] F35 — Two effort instructions in the coordinator

**Location:** `_lym/discussion/decision-record.md:161`

**Issue:** The launch passage from `internal/shuttleengine/claudeengine/subagents.go` tells the session which effort each subagent gets by model.
A lead's launch replaces it, but the coordinator keeps it beside the spec's own rule.

### [LOW] F36 — Most `doc.go` files can no longer grow

**Location:** `_lym/discussion/decision-record.md:398`

**Issue:** I counted 123 of 225 tracked `doc.go` files with more than 40 comment lines.
The entry asks for the limit, but the record does not state this effect on ordinary runs or the way forward.

### [LOW] F37 — The finding count names no command

**Location:** `_lym/discussion/decision-record.md:498`

**Issue:** I ran today's lint with git's empty tree as its base, and it reported findings on old lines across the tree.
That case fits the criterion, which names no command and no sign that the new rules ran.

### [LOW] F38 — Messages fit only the old rules

**Location:** `_lym/discussion/decision-record.md:418`

**Issue:** `commentLintFindings` in `internal/loomshed/verifygate.go` tells the fixer to break or split lines.
For a long block or a named package that advice is wrong.

### [LOW] F39 — The `none` kind contradicts the D11 criterion

**Location:** `_lym/discussion/decision-record.md:482`

**Issue:** The table says `none` refuses every source file, while the criterion has every kind pass a comment-only change.

## Focus points judged sound

- **Plugins and preloading (D8):** the sampler role and the language skills turn `scribe` on for the coordinator, and a lead preloads its campaign's skills. F25 is the one gap.
- **Transcript facts (D8, D9):** I read subagent transcripts of Claude Code 2.1.357 that carry model, effort, usage and an end-of-turn stop reason, as the record states.
- **No new module (D11):** the tree-sitter grammars stand in `go.mod` as indirect requirements through quarry v0.8.0.
- **Two tasks for the entry's one (D2):** a stated assumption with a reason, and `--campaign` files one.
- **`wave --green` (D14):** its bound is stated and holds, since Finalize's gate judges the result.
- **The landing risk:** a statement of fact, not a question for the parent.

## Rejected

- Existing-paths, on the row-end format step as a possible code change after the proof: kept only as F32, since a formatter keeps behavior.
- Interactions and walkthrough, `--leave-out` after a rename as a finding of its own: the same defect as F10.
- Bound-breaker, a lead that finished while the coordinator was down: the same defect as F3.
