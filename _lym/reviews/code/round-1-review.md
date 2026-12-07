---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: contracts/stencils/autonomy/autonomy-answerer.md#When you hand the question on
    summary: At full autonomy the raddle agent's approval ask reaches a cold answerer before the orch, and nothing stops the answerer from approving the split, so a proposal can be filed on an approval the parent never gave
    fix: "In contracts/stencils/autonomy/autonomy-answerer.md, add a bullet to the list under `## When you hand the question on`: `- The question asks you to approve a raddle proposal, or to name what to change in one: a raddle split's approval is the orch's alone.` In contracts/orchrole/orch-role.md, section `## A raddle split's approval`, add a sentence after the `waits for your approval` paragraph saying that when the raddle agent's ask reaches you as an `[autonomy] question` forward, its quoted question is that ask: handle it by this section and answer it through the forward's mail id, never by the forward's generic narrower-reading rule. Unverified: that the forward file written by `writeForward` in internal/autonomyengine quotes the asker's text in full, which the orch-role sentence relies on. Not read."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md#Merge danger
    summary: The door is called two-way, but the diff adds the mode value parent to the tracked raddle state record, and a binary from before the change reads that value as auto mode and files an unapproved proposal, so a revert is not clean
    fix: "In _lym/landing/summary.md, `## Merge danger`, change the line `**Door:** two-way` to `**Door:** one-way`, and keep `**Blast radius:** raddle`."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/raddleverbs.go:2
    summary: The file header still says raddle-approve records the operator's approval, but under autonomy it records the parent's
    fix: "In internal/loomcli/raddleverbs.go line 2, replace `the second records the operator's approval of it.` with `the second records its approval, by the operator or, under autonomy, by the run's parent.`"
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/recipes/raddle-recipe.yaml:3
    summary: The recipe header says Raddle-Write ends on the operator's approval or, in auto mode, on the finished proposal, and leaves out parent mode, which ends on the parent's approval
    fix: "In contracts/recipes/raddle-recipe.yaml line 3, replace `ends on the operator's approval of the proposal, or on the finished proposal when the run is in auto mode.` with `ends on the approval of the proposal, the operator's or under autonomy the run's parent's, or on the finished proposal when the run is in auto mode.`"
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/loomengine/raddletable_test.go:94
    summary: The new parent-mode block in TestRaddleTable asserts static prompt prose, and the same test's wants already holds the whole raddleModeRules text for the mode, which contains both phrases
    fix: "In internal/loomengine/raddletable_test.go, delete the block `if tt.mode == RaddleModeParent { wants = append(wants, \"lym creel post --parent --expect-reply\", \"your parent's explicit approval\") }`. Unverified: that the test still fails when the parent-mode text is broken. The `raddleModeRules(tt.mode, ...)` entry in wants and the other-mode loop are what would catch it."
  - id: F6
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/raddle/raddle-template-agent.md:151
    summary: The line forbidding the question tool says in either mode, and there are now three modes
    fix: "In contracts/stencils/raddle/raddle-template-agent.md line 151, replace `in either mode.` with `in any mode.`"
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:972
    summary: The raddle report is described as saying whether the operator changed the proposal, but in parent mode the parent's requested changes alter it
    fix: "In docs/overview.md line 972, replace `whether the operator changed the proposal` with `whether its approver changed the proposal`."
---

### [MEDIUM] At full autonomy a cold answerer can approve the raddle split in the parent's place

**Location:** `contracts/stencils/autonomy/autonomy-answerer.md`, the hand-on list.
**Issue:** At halts or full, the raddle agent's `lym creel post --parent --expect-reply` is routed to the run's autonomy module whenever its dobby is live and fresh.
The routing goes through `orchroute.RunPostReceiver`, which `postNotice` calls.
The module makes an ask that expects a reply into a `KindQuestion` item (`internal/autonomyengine/mailbox.go:127-129`).
At full it starts a cold answerer before mailing the orch (`mailbox.go:142`, `ActionAnswererStart` reads `lym` at full).
The answerer stencil hands a question on only for an open design choice, a widened scope, a cross-run view or doubt.
Nothing in it says a raddle approval is never its to give, so an answer of "approve" is relayed to the raddle agent, which then runs `raddle-approve`.
That files a split on an approval the parent never gave, against the entry's "files it only after the parent approves" and the new orch-role text, "the approval is yours".
When the ask does reach the orch, it comes as an `[autonomy] question` forward that carries the generic narrower-reading instruction.
The orch-role section keys on a line opening `raddle: ...`, so it does not plainly cover that forward.
Severity is MEDIUM rather than BLOCKING because the answerer's doubt clause probably hands most split approvals on, but nothing guarantees that.

### [MEDIUM] Merge danger calls a two-way door over a record value older binaries misread

**Location:** `_lym/landing/summary.md`, `## Merge danger`.
**Issue:** The diff adds `parent` to the values of `mode` in the tracked raddle state record (`internal/loomshed/raddlestate.go:34`, under `_lym/raddle/`).
A binary from before this change tests `Mode == RaddleModeInteractive` in Raddle-File's `verify`, in `clearLastAttempt` and in `StoreCold`.
It would treat a run recorded in parent mode as auto: it skips the approval match and files the proposal without an approval.
A revert while such a run is in flight is therefore not clean.
The rubric makes a `two-way` call a finding when the diff changes a record format another binary reads.

### [LOW] raddleverbs.go header names only the operator's approval

**Location:** `internal/loomcli/raddleverbs.go:2`.
**Issue:** The header says the second verb "records the operator's approval of it". The diff makes it record the parent's approval under autonomy too, and it updated the verb's help and doc comment but not this header.

### [LOW] Raddle recipe header leaves out parent mode

**Location:** `contracts/recipes/raddle-recipe.yaml:3`.
**Issue:** The header says Raddle-Write "ends on the operator's approval of the proposal, or on the finished proposal when the run is in auto mode". A parent-mode session ends on the parent's approval record, which the header does not describe.

### [LOW] Static-prose assertion added to TestRaddleTable

**Location:** `internal/loomengine/raddletable_test.go:94`.
**Issue:** The new block appends two phrases of the parent-mode text to `wants`.
The rubric's test-economy rule makes a new assertion on static prose a finding.
It is also redundant: `wants` already holds `raddleModeRules(tt.mode, ...)` whole, and the other-mode loop checks that the mode text is selected.

### [NIT] "in either mode" in the raddle stencil

**Location:** `contracts/stencils/raddle/raddle-template-agent.md:151`.
**Issue:** The rule that forbids the question tool says "in either mode", but the stencil now serves three modes.

### [NIT] Overview says the raddle report tracks the operator's changes

**Location:** `docs/overview.md:972`.
**Issue:** The report says "whether the operator changed the proposal". In parent mode the changes come from the parent's answers.

## Rejected

- The dobby's declared wait (`internal/battencli/dobbynotice.go:263`) still keys on interactive mode only. This is no defect: a parent-mode agent waits on a creel ask, which the shuttle's reply hold covers for non-interactive runs, and the change description states the choice.
- A run whose mode was recorded as `auto` under forced autonomy before this change keeps filing without approval. This is no defect: the mode is recorded once per run by design, and the entry asks for no migration of runs in flight.

Focus coverage: all four focus entries were driven.
Approval bypass in parent mode: Raddle-File's hash match, and the approval cleared on return, close the revision, resume, re-run and stale-approval paths; the answerer route is F1.
The loop and its refusals: the code-correctness lens ran them and found them correct.
Mode derivation: halts and full give parent without reading the key, off follows the key as before, and a mid-run level change keeps the recorded mode.
Instructions against the code: they agree, bar F1's routing gap and the stale texts in F3, F4, F6 and F7, and no orch-role rule is weakened.
