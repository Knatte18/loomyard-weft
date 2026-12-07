---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-scope
    location: internal/shuttleengine/codexengine/codexengine.go#Prepare
    summary: A read-only Codex launch carries the shell rows alone, so an answerer on a Codex model can apply_patch any file. The Goal's deny rules for any write outside the verdict file are missing, and the PATTERN-engine-parity background was edited to exempt the gap without a declared change.
    fix: "In codexengine's Prepare, refuse a spec with ReadOnly set, returning an error that opens with `codexengine:` and names the way forward (`set beam.answerer to a Claude model-spec`). startAnswerer then fails, offerAnswerer reports false, and the question goes to the orch as before. Add a row to TestPrepare_InstallsGuardsFromItsInputs (internal/shuttleengine/codexengine/prepare_test.go) that expects the refusal. Replace the ReadOnlySpecHoldsTheReadOnlyRows case in codexengine/manifest_test.go with that refusal or drop it. Update the readOnly comment in codexengine/guards.go and the codexengine/doc.go paragraph so they say Codex refuses a read-only launch. Rewrite the read-only-edit-deny bullet in pattern/PATTERN-engine-parity.md so it says a read-only launch runs on Claude alone. The alternative is to bound writes through Codex's own sandbox channel. That is unverified: the workspace-write sandbox (codexengine/command.go) bounds writes to the dobby worktree that the session runs in, not to the verdict file."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/answerer.go#relayAnswer
    summary: An answer creel refuses, such as one past the 8 KiB line budget one hook delivery carries, is dropped and its entry removed. The question is then never handed on, and the asker waits until creel's fallback sweep.
    fix: "In relayAnswer, when creelengine.IsDaemonRefusal(err) holds, replace the drop with `return m.startHandOn(ctx, entry, \"creel refused the relay of the answerer's answer (\" + err.Error() + \"), which was: \" + answer)`. Pass ctx into relayAnswer from settleAnswerer. The forward file carries the answer, so nothing is lost. Keep the hub event, reworded to say the answer was handed on."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/autonomy/autonomy-kind-question.md:3
    summary: The question and chase instructions still branch on the orch's own autonomy, "When your own autonomy is `full`" and "At your own autonomy `full`". The diff removed the level line and role-autonomy.md's rule on reading its level, so the orch cannot tell which branch holds.
    fix: "In autonomy-kind-question.md, drop the level condition and state the narrower-reading rule outright, since this fragment reaches the orch only under the orch verdict. In autonomy-kind-chase.md:7-8, replace the two level sentences with the rule for the item's verdict. Under the orch verdict (full), leave a stall with no settling action open, because it is posted as a knock-off after its chase. Under the operator verdict, the frame already tells the orch to relay. Where one fragment cannot serve both verdicts, split the rule so the module picks it by verdict, and no line asks the orch for its own level."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: lens:code-affected-set
    location: contracts/stencils/autonomy/autonomy-kind-gate-hold.md
    summary: Rules of the deleted role-autonomy.md that the Goal did not ask to drop have no new home. They are the ban on changing beam.autonomy to pass a held round, the ban on accepting a round the arbiter handed on over an unreadable input, and the rule to post no held line where lym already posted one. Also dropped is the full-level rule that an operator cell is no ask, which docs/overview.md still states.
    fix: "Append to autonomy-kind-gate-hold.md: `Never change beam.autonomy to pass such a round: that change stays the operator's.`, `Never accept a round the arbiter handed on over an input it could not read.` and `lym may have posted the [operator] held line of a hold that failed, so post none where you see it.` For the no-ask rule, either make the operator frame say that at full the orch holds the run or leaves the entry instead of asking, or delete the line `An operator cell at full is no ask: the orch holds the run or leaves the entry.` from docs/overview.md's Autonomy section, so the overview and the stencils agree."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The Merge danger section calls the door two-way. Yet the diff changes what beam.autonomy full means, since a run agent's question now goes to a cold answerer rather than the orch, and it adds the answerers key to the module's relay record. Its blast radius, autonomy, names less than the diff can break. The orch's prompt changed for every orch at every level, off included, and the shell guard's shared notWordFrom helper changed.
    fix: "In _lym/landing/summary.md's ## Merge danger section, set `**Door:** one-way` and `**Blast radius:** hub`."
  - id: F6
    severity: MEDIUM
    class: scope
    origin: lens:code-tests
    location: internal/autonomyengine/answerer_test.go#TestModule_AnswersAQuestionAtFull
    summary: No test pins the settling of an answerer by a restarted module from the relay record. None pins the stop and settle of an answerer whose run left the dobby. Both decide whether a question is left held with nobody to settle it.
    fix: "In TestModule_AnswersAQuestionAtFull, after a question starts an answerer, build a second module with w.newModule(), write an answer verdict, tick the new module, and assert the asker receives the relayed reply. Then start an answerer on another question, set w.listedRuns to nil, tick, and assert shuttle.stopped holds its guid and the question is settled unanswered (its creel log carries the unanswered event). It is unverified that the test still fails once the restart settle is broken."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/answerer.go#offerAnswerer
    summary: A question taken again after a failed Sent update starts a second answerer. RemoveAll deletes the first one's directory, putAnswerer overwrites its entry, and the first strand is never stopped.
    fix: "In offerAnswerer, after the seam checks, read the relay record with m.readRecord(). When record.Answerers holds item.ID, return true without starting another answerer. On a read error, return false."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/answerer.go#settleAnswerer
    summary: An entry whose HandOn is set skips the original-state check. So when removeAnswerer fails after a successful hand-on, the next tick forwards the question to the orch a second time.
    fix: "In settleAnswerer, move the `if entry.HandOn != \"\"` branch below the originalStateOf and run-left checks. In handOnQuestion, before dispatch, read the relay record. When record.Forwards already holds an entry whose OriginalID equals entry.OriginalID, only call removeAnswerer."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shellguard/readonly.go#readOnlyWritePattern
    summary: A redirect `>&file` with a non-numeric word passes the read-only write row. The target excludes every word opening with &, but bash writes stdout and stderr to the file the word names.
    fix: "In readOnlyWritePattern, add the alternative `&[^0-9[:space:]-]` to the target group beside the notWordFrom and quote alternatives, so only `&` followed by a digit or `-` passes. Add the deny row {\"read-only-write\", \"redirect_both_streams_into_a_file\", \"echo x >&out.txt\", true} to TestRows_PatternsDenyAndAllow, and keep the fd_duplication allow row."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/autonomyengine/answerer.go#settleAnswerers
    summary: AnswererDeps documents a nil Shuttle as starting no answerer. But settleAnswerers calls answererDeadline and stopAnswerer, which dereference Shuttle unconditionally, so a module without the seams that reads a record holding answerer entries panics.
    fix: "In settleAnswerers, after reading the record, return nil when m.deps.Answerer.Shuttle is nil, leaving the entries for a module that has the seams."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/role-slack.md:20
    summary: The role still branches on a level, "Where the hub's autonomy is `halts` or `full`", though the level is per worktree and the orch's prompt no longer carries it.
    fix: "Replace the line with: `lym may post only a reply that opens with [operator], so open every reply meant for the operator with it.`"
  - id: F12
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/settings.go#buildSettings
    summary: The doc comment says PreToolUse always ends with the web hook, but a read-only launch has the edit deny appended after it.
    fix: "Reword the doc line to `PreToolUse ends with the web hook, bar the edit deny addReadOnlyEditDeny appends after it for a read-only run.`"
---

### [BLOCKING] A read-only Codex launch has no deny of writes outside the verdict file

**Location:** internal/shuttleengine/codexengine/codexengine.go#Prepare

**Issue:** The Goal builds the launch's guard "applied by claudeengine and codexengine with deny rules for any write outside its verdict file", and its acceptance criterion asks for the same. Under Codex, `guardInputs.readOnly` installs the shell rows alone, and `apply_patch` can write any file. The diff documents the gap in `codexengine/guards.go` and `codexengine/doc.go`. It also adds a bullet to `pattern/PATTERN-engine-parity.md` exempting the guard, though the task declares no change to that entry and no `Pattern-Departure:` trailer names it. PATTERN-engine-parity requires every guard a role gets on one engine on the other engine too, through that engine's own channel. A role launch that cannot carry it should not start.

### [MEDIUM] An answer creel refuses is dropped and never handed on

**Location:** internal/autonomyengine/answerer.go#relayAnswer

**Issue:** `ReplyWith` refuses a reply whose line exceeds `boundaryClaimBudget` (8 KiB). Nothing bounds the answerer's answer. On a daemon refusal, `relayAnswer` logs, removes the entry and returns. The held question then goes unmarked: it reaches the orch only through the fallback sweep, if at all, and without the answer or a reason.

### [MEDIUM] Module instructions still ask the orch for its own level

**Location:** contracts/stencils/autonomy/autonomy-kind-question.md:3

**Issue:** `autonomy-kind-question.md` and `autonomy-kind-chase.md` condition rules on "your own autonomy `full`". After D5 the orch gets no level line and no rule for reading one. PATTERN-autonomy-module asks that the orch's behaviour not depend on the level.

### [MEDIUM] Rules of role-autonomy.md dropped without a new home

**Location:** contracts/stencils/autonomy/autonomy-kind-gate-hold.md

**Issue:** The rules on beam.autonomy, the unreadable input and the held line from "A round the table holds" are found in no stencil, role file or Go. The Goal moves the level-bound rules; it never drops them. The overview still states the full-level no-ask rule that no instruction now carries.

### [MEDIUM] Merge danger called two-way with too narrow a blast radius

**Location:** _lym/landing/summary.md

**Issue:** The diff changes what `beam.autonomy: full` does with a run agent's question, and the relay record gains a key. Under the rubric, a two-way call on a change to what a config setting means is a finding. The orch prompt change reaches every orch at every level, and the shell-guard helper change reaches every row, so `autonomy` names less than the diff can break.

### [MEDIUM] The restart and run-left settle paths of the answerer are untested

**Location:** internal/autonomyengine/answerer_test.go#TestModule_AnswersAQuestionAtFull

**Issue:** Both answerer tests drive one module instance and never drop the run from the listing. A break in settling from the relay record leaves a question held with nobody to settle it.

### [LOW] A second start on the same question orphans the first answerer

**Location:** internal/autonomyengine/answerer.go#offerAnswerer

**Issue:** No check for an existing `Answerers[item.ID]` entry runs before `startAnswerer`. Its `RemoveAll` and `putAnswerer` discard the first answerer's directory and strand GUID.

### [LOW] A hand-on retried after a failed removal forwards twice

**Location:** internal/autonomyengine/answerer.go#settleAnswerer

**Issue:** The HandOn branch runs before any check that the question already went out, so a failed `removeAnswerer` after a successful dispatch sends it again.

### [LOW] `>&file` passes the read-only write row

**Location:** internal/shellguard/readonly.go#readOnlyWritePattern

**Issue:** The `&` first-character exclusion lets through every `>&word` target, not only fd duplication.

### [LOW] A nil Shuttle seam panics in the settle path

**Location:** internal/autonomyengine/answerer.go#settleAnswerers

**Issue:** The type's doc says a nil seam starts no answerer, but settle dereferences it. The one production caller sets it.

### [LOW] role-slack.md still names a level for the hub

**Location:** contracts/orchrole/role-slack.md:20

**Issue:** The level is per worktree, and the orch's prompt is meant to carry none.

### [NIT] buildSettings doc on the hook order is stale

**Location:** internal/shuttleengine/claudeengine/settings.go#buildSettings

**Issue:** The edit deny is appended after the web hook for a read-only run.

## Rejected

- code-tests F-T2 (no test of the chase guard or markHeld for answerer ids): neither guards a lost question or a corrupted record, and the rubric makes a missing test for a single case no finding.
- code-tests F-T3 (item_test's four action rows duplicate TestDecide_ActionRows): the acceptance criterion names the stale ruling note, the draft task and the held round in this table, with each verdict from stopclass.Decide, so the answer key asks for these rows.
- code-affected-set F2 as a separate finding: merged into F1, which carries the parity background edit.
- The stopclass.RenderActions allowlist entry: PATTERN-test-only-code admits a helper that reads its own package's state, and RenderActions reads stopclass's unexported table.
- The pointer to role-autonomy.md in docs/research/orch-unattended-rules.md: a dated report, not a live pointer.
