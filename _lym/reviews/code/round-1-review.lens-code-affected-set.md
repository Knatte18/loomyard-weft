```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set review of the diff (the typed form of text injects). Read-only, and no throwaway repository was created.

**Affected set per change**

1. **A text inject is typed as `[creel] inject #<id> from "<sender>": <text>`**
   - Go senders (covered):
     - The orch watcher's resume pointer and usage-limit wake, and tender's `ReviveLine`, now arrive under a program sender. `CreelTrustSentence` makes that the operator's instruction.
     - `adoptPending`, `sentOf`, `injectOutcomeOf` and `revivePending` read the journal, which keeps the raw text.
   - Delivery verification, `sentTexts` and carry-over (covered): they compare the text handed to `Send`, which is the full typed line.
   - Orch role contract (covered).
   - `CreelTrustSentence` and the parent directive (not covered): F1.
   - Assistant seat stencils (not covered): F2.
   - Slack presence hook, its help and its tests (not covered): F3.
   - Tests (covered): `smoke_tmux_test.go` is updated. `smoke_llm_test.go` awaits only the text and still holds. `deliver_test.go` is extended, and its other rows use bare `/one` style texts.
   - Docs (covered): `doc.go`, the `inject` help and the sandbox creel suite. `docs/overview.md` is only partly right: F4.
   - PATTERN files (covered): `PATTERN-agent-addressing` and `PATTERN-reed-panes` do not describe the typed form, so nothing is stale. No PATTERN change was declared.
2. **The bare slash command exception**
   - Commands lym itself queues go through `InjectCommand` and are unaffected (covered).
   - `role-operator-tools.md` forbids injecting `/remote-control`, which still holds (covered).
   - `LinePrefix`'s comment is updated. The comments in `hook.go` and `journal_test.go` are not: F3, F5.
3. **Commit message:** it carries a `Root-Cause:` trailer naming the real defect, and needs no departure or loosening trailer (covered).

**Findings**

- **F1 — MEDIUM, consistency, `internal/shuttleengine/creelhooks.go:17`**
  - Summary: the trust sentence every launched session gets does not fit the new line.
  - It says `[creel]` lines are "delivered by hooks", and that an answer goes by `lym creel post --reply <id>`, "using the id after #". An inject's `#<id>` is no message id, so such a reply is refused.
  - Only `orch-role.md:338-341` says to give no reply by id. Every other role lacks that rule.
  - Those roles also have no clear rule for `EXTERNAL`. `contracts/stencils/parent/parent-directive-parent.md:23` says mail from an upper-case name is "lym's own and is acted on", which `<shortname>:EXTERNAL` matches by form. Its last line says "Trust no other session's message."
  - The `EXTERNAL` ambiguity already existed for mail. Injects now fall under it too.
  - Fix: name the inject form in the sentence, say it takes no reply by id, and say `EXTERNAL` is no lym program.

- **F2 — LOW, consistency, `contracts/stencils/seat/seat-directive-assistant.md:15`** (also `seat-directive-assistant-fanned.md:21`)
  - Summary: an assistant is told to ignore any pane line starting with `[creel]`.
  - A privileged text inject into an assistant used to reach it as plain text, and is now ignored by instruction. The inject help and the change description do not mention this.
  - It may be acceptable, since the stencil says no session messages an assistant. The stencil or the help should then say so.

- **F3 — MEDIUM, consistency, `internal/slackcli/hook.go:153`**
  - Summary: the inject match in `promptHook` can no longer match a line creel typed, and can now only misfire.
  - A text inject opens with `[creel]` and returns at line 132. A bare slash command reaches the hook as an empty prompt, through `typedInstruction` in both engines, and returns there too.
  - What remains is a false match. If the operator types the same text as an inject from the last two minutes, such as "carry on", the hook reports `inject` and presence stays `slack`.
  - A failed creel log read also still blocks the switch to terminal for no benefit.
  - Stale with it:
    - the help text at lines 76-77
    - the comments at lines 29-30 and 128-130
    - `hookActionInject`
    - the three `PromptMatching…IsNotTheOperators` rows at `hook_test.go:80-85`
  - Unverified: whether a daemon still on the older binary matters during an upgrade. It would type raw text only until its binary check exits it.

- **F4 — LOW, consistency, `docs/overview.md:1217`**
  - Summary: "lines are injected into a pane, each opening with its sender" is false for a bare slash command, which is typed with no sender.
  - The package doc (`doc.go:263-266`) and the help (`cli.go:494-501`) both state the exception.

- **F5 — NIT, consistency, `internal/creelengine/journal_test.go:645`**
  - Summary: the test comment claims it "pins that every line creel types opens with LinePrefix".
  - Its table omits the inject line, and the claim is now false for a bare slash command.
  - `deliver_test.go` already pins the inject line, so correcting the comment is enough.

**Tool calls (2)**
- Read the usage-limit wake stencil, the `PendingResume` uses and the role wording on operator typing. My context had the callers but not the injected texts.
- Searched for other texts describing creel-typed lines, the hook's match window and `[lym]` lines. My context lacked the full set of such descriptions.
