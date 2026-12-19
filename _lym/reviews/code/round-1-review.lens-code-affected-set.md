```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, I listed what reads, calls or describes it, and checked whether the diff left any of it wrong.

**Per change, the set found and whether it is covered**

- **`MachineBridge.SendReady(orch, machine)` signature.** Covered.
  - Callers: `postMachine` (`crossmachine.go:125`, passes `address.Machine`) and `replyAcrossMachinesLocked` (`crossmachine.go:205`, passes `original.SendingMachine`).
  - Implementations: `slackBridge` (`slackbridge.go:80`) and `creelfake.Bridge` (`bridge.go:45`).
  - Tests: `slackbridge_test.go:204,226`.
  - Interface doc: `crossmachine.go:30-36`.
  - Package docs: `creelengine/doc.go:535-546` and `slackengine/doc.go:64-69`.
  - The relay handover keys on `message.ReceivingMachine` (`bridgeout.go:158`). The journal writes that field from the same value the gate is handed (`crossmachine.go:224` for a reply; `address.Machine` for a post). The gate and the handover use the same name.
- **Refusal of a sender with no button.**
  - The new text names no slack button (`slackbridge.go:88-89`). It is asserted by the rows `PairsOrch…`/`ALinkCarryingMailLetsNoPairsOrchPost` with `forbid`, and no other test or doc quotes the old text.
  - `RelayPostReady`'s own text "has no slack button, so the Slack relay drops its mail" (`slackbridge.go:188`) is about posts to `&lt;shortname&gt;:SLACK`, not machine mail, so it is correctly unchanged.
- **Button-off refusal text.** Covered.
  - The old wording "cannot cross machines" has no reader left.
  - The new text keeps "press the button on its status bar", which `TestSlackBridge` and the new `TestCreelCLI` row assert.
- **`peerLinkStep` text.** It is read only by `TestSlackBridge` rows and the operator. Covered.
- **`machineHoldWayForward` and `peerLinkWayForward`.**
  - The output reaches `noticeReturnedLocked` (`outbound.go:170`).
  - `machinemail_test.go:170` asserts "slack relay runs" and the reason. Both stay in the text, because the link text is appended after them.
  - No other doc or stencil quotes the hold wording.
- **`Meeting.CarriesMail`.**
  - Callers: `bridgeout.go:83` and `slackbridge.go:93`.
  - It is `lymnet` API, called from lym through that API. It imports nothing new, so `PATTERN-network-module` holds. Covered.
- **`lym peer list` output: new `linked`, `mail` and `meetings_error` keys.**
  - Reader: `peercli/cli_test.go:296`, which is strengthened, and the other `approved here` assertions at lines 285, 305 and 318 still hold.
  - Docs: `peercli/doc.go:70`, which adds the line, and the `list` Long (`peercli/cli.go:378-379`), whose generic "link state" covers them.
  - D4's way forward names them. Covered.
- **"Slack bridge" renamed to "machine bridge" in the no-bridge refusals.** The reader `verbs_test.go:430` is updated, and no other reader exists. Covered.
- **The post verb's Long (`cli.go:348-373`).**
  - The dropped sentence "--expect-reply marks the message as expecting a reply, as --wait-reply does" is still carried by the flag's usage at `cli.go:473`.
  - The stencils that use `--expect-reply` depend on the flag, not the Long text.
  - The cap test is `cmd/lym/clitree_test.go:280`. Covered.
- **The Across machines rule in `pattern/PATTERN-agent-addressing.md:24`.**
  - The `PATTERN.md:65` overview line is unchanged, as D5 requires, and no PATTERN change is declared.
  - The rule's "Held by" line (`PATTERN-agent-addressing.md:28-30`) is not updated (F2).
- **Orch role text on posting across machines.** `contracts/orchrole/role-slack.md:24` is left stale (F1).
- **Commit messages.**
  - No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer is present, and none is needed: no test assertion was widened.
  - The `TestSlackBridge` rows that were rewritten keep each old phrase.
- **Other docs.** `docs/research/no-fake-other-modules.md:67` "Slack bridge" is a research report that records a study, so it is not flagged.

**Findings**

- **F1.** MEDIUM · consistency · `contracts/orchrole/role-slack.md:24`
  - Summary: The orch role's only instruction for posting across machines still reads "Post to an orch on another machine with `lym creel post &lt;machine&gt;::&lt;name&gt; "&lt;text&gt;"` while your slack button is on." After D1 the hub's or a beam's orch posts with no button over a link that carries mail, so this file still ties machine mail to the slack button, which is the wording D5's opening says is corrected.
  - Fix: Reword it as D5 words the post help: the hub's or a beam's orch posts over a link that carries mail to that machine without Slack, and otherwise while its slack button is on.
  - Evidence: `contracts/orchrole/role-slack.md:24`, `_lym/discussion/decision-record.md:134-139`.
- **F2.** LOW · consistency · `pattern/PATTERN-agent-addressing.md:28`
  - Summary: The Across machines rule now carries the link-route send gate, but its "Held by" line still names only the tests in `internal/creelengine` and `internal/slackengine`. The new clause is held by `TestSlackBridge` and the new `TestCreelCLI` row in `internal/creelcli`, which the line does not name.
  - Fix: Add the `internal/creelcli` tests to the "Held by" line.
  - Evidence: `pattern/PATTERN-agent-addressing.md:24,28-30`; diff 001, `slackbridge_test.go` rows and `cli_test.go` row.

I created no throwaway repositories.

Tool calls:
1. A grep for old refusal phrases, `approved here` and `SendReady(` callers, `peer list` docs, and button wording in the package docs: my context lacked the full set of readers.
2. The `peercli` `list` Long, the `PATTERN.md` agent-addressing line, the diff stat of `PATTERN.md` and `contracts`, and a grep for "slack button is on" in stencils: to check the docs and stencils that describe the changed output and rule.
3. The `role-slack.md` load condition in `orch-role.md` and the head of `role-slack.md`: to judge whether line 24 binds an orch's cross-machine posting.
