```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff I traced everything that calls, reads, asserts or describes it, and checked whether the diff leaves any of it wrong.

**Per change: the affected set, and whether it is covered**

1. **`raddleProposeVerb` posts no notice in parent mode** (`internal/loomcli/raddleverbs.go`)
   - Covered: the verb's doc comment, the `raddle-propose` help text and `docs/overview.md:1530` are updated.
   - Covered: the `raddleModeRules` parent text in `internal/loomengine/raddletable.go` now says the ask is the one message.
   - Covered: in `contracts/orchrole/role-raddle-split.md`, the parent-approval notice line is gone and the ask is the trigger. `orch-role.md` adds the raddle-sender trigger.
   - Covered: a grep for "waits for your approval" and "waiting notice" finds no other reader outside docs/research. docs/research is a historical study and is not touched.
   - Covered: the `"notice_posted": needsNotice` output now reads false in parent mode. No reader of the key in this verb's output was found; `battencli` has an unrelated key of the same name.
   - Covered: test `TheNoteNamesTheApproverAndOnlyTheOperatorsApprovalPostsANotice` is updated. Test `AFailedNoticeIsPostedOnTheNextPass` uses the fixture's default mode, which is not parent, so it still holds.
   - Covered: `loomshed.RaddleState.NoticeSession`'s doc ("the session whose waiting notice went out") stays true.
2. **`raddleApproveVerb` skips the notice check in parent mode**
   - Covered: the doc comment, the `raddle-approve` help text and the new test row `AParentModeProposeNeedsNoNotice` are updated.
   - Covered: the refusal row with an empty mode still refuses.
3. **`agentname.RoleRaddle` added; `loomengine.raddleRole` now takes its value from it**
   - Covered: `raddletable.go:150` `RolePrefix` uses it.
   - Not covered: `internal/testkit/envkit/envkit.go:412` still writes the role as the literal `RolePrefix: "raddle"`. That is a second copy of the spawned role's name, which PATTERN-agent-addressing (`pattern/PATTERN-agent-addressing.md:45`, "a spawned role is its module's constant") and PATTERN-code-conventions (one named constant per stale-able name) rule out. It is a test kit and the copy predates the diff, but the diff is what creates the canonical constant.
   - Covered: `agentconfig.RoleRaddle` is a separate config-role type, so no conflict.
   - Covered: `hubevents/importance.go` `decidingCallers` does not need the raddle agent, since it takes no deciding calls.
4. **Relay `offerAnswerer` / `answererMaySettle` route a raddle sender to the orch**
   - Covered: `mailbox.go:328` is the only caller, and with `false` it dispatches to the orch.
   - Covered: the `doc.go` package doc and `docs/overview.md:2762-2765` are updated.
   - Covered: `contracts/stencils/autonomy/autonomy-answerer.md` drops its raddle bullet.
   - Covered: the orch is the forward's addressee. `autonomy-verdict-orch.md` with `autonomy-kind-question.md` gives it "Answer it yourself … reply to the id of the mail that named this file". That is consistent with `role-raddle-split.md`'s "replying to the id of the mail that named the file".
   - Covered: `role-run-calls.md:104` ("answered as its instruction says") still holds, and `orch-role.md` routes raddle senders to `role-raddle-split.md`.
   - Covered: `PATTERN-run-relay` ("starts the answerer, or mails the orch one `[relay]` line") still holds.
   - Covered: `answerer_test.go` adds a raddle-sender question and asserts no new start and a `verdict: orch` forward.
   - Covered: `mailbox.go:279`'s comment ("A question goes to an answerer instead, unless none starts.") and `answerer.go:58` stay true in substance.
5. **`role-raddle-split.md` record-change ask names `lym loom decision add|replace &lt;slug&gt; --by parent`**
   - Covered: `internal/loomcli/decisioncmd.go:37,54` shows that `--by parent` is a valid label. `replace` exists, per `decisionreplace_test.go`.
6. **Declared PATTERN changes**
   - None declared, and no `PATTERN.md` or `pattern/` edit is in the diff. Nothing to check.
7. **Commit messages**
   - The main commit carries `Root-Cause:` naming both defects the diff removes. The fix commits carry no trailers that need judging.

**Findings**

- **LOW · consistency** · `internal/testkit/envkit/envkit.go:412`: after the diff names the raddle agent's role `agentname.RoleRaddle`, the test kit's fake raddle table still writes the role as the literal `"raddle"` instead of using the constant.
  - Evidence: `envkit.go:412` `RolePrefix: "raddle",`; `pattern/PATTERN-agent-addressing.md:45`; `internal/agentname/agentname.go:65-66`.
  - Fix: use `agentname.RoleRaddle`.

No throwaway repository was created.

Tool calls:
1. Grep of `pattern/`, `PATTERN.md`, docs, contracts and Go for raddle, notice and answerer text: the manifest did not cover rule docs or other readers of the changed strings.
2. Read `PATTERN-run-relay.md`, the raddle-proposal test at `config_test.go:304`, and answerer mentions in orchrole, autonomy stencils and docs: needed to check the relay rule and the stencils that describe the route.
3. Read the end of the `raddleverbs_test` failed-notice test, the autonomy stencil list and the role-constant users: needed to check the default-mode assumption and the forward-instruction stencils.
4. Read `autonomy-verdict-orch.md`, `autonomy-kind-question.md`, `autonomy-question-narrow.md` and `role-run-calls.md` on questions: needed to check that the orch's forward instruction matches `role-raddle-split.md`.
5. Read `envkit.go:405-415`, PATTERN-agent-addressing's role rule, `hubevents/importance.go` and `role-run-calls.md:99-110`: needed to check the other uses of the role name.
6. Grep of `decisioncmd.go` for `--by`: needed to confirm that the record verbs named in `role-raddle-split.md` exist.
