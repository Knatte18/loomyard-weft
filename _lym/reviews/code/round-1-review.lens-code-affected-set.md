```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**Per change, the set found**

1. **`Board.ImportIssue` refuses untrusted issues; `ImportRequest.Vetted`; `WaitsForVetting`**
   - Callers: `boardcli.intakeImport`, the real-GitHub test and the boardengine tests. Covered.
   - Docs: `boardengine/doc.go`, `boardcli/doc.go`, `hubissues/doc.go`, `docs/overview.md`, the board skill. Covered.
   - The settlement table, which decides what the orch may do without the operator: **not covered (F1)**.
2. **No import sets `outsider_text`**
   - Readers: triage covered set, sweep, triage guard, merge, recurring filing, replay. All still correct for older entries.
   - Stencils and roles naming the mark (`beam-template-triage-agent.md`, `beam-template-board-tidy.md`, `role-triage.md`, `autonomy-kind-triage.md`): still correct.
   - Fixtures in `triageguard_test.go`, `intakeguard_test.go` and `dobbyintake_integration_test.go`: reseeded.
3. **`intake list` and `intake start` print `waiting`**
   - Intake stencil, `role-intake.md`, skill and command help: covered.
4. **`intake close` refuses from the strand**
   - Help, skill, stencil and strand tests: covered.
   - `docs/tenter-network.md` and `PATTERN-tent-exits`: unaffected.
5. **`import` help text**
   - Two rules dropped that the change did not force (**F4**).
6. **The `[dobby intake]` line names waiting issues and now also goes out with no agent**
   - `autonomy-kind-intake.md`: changed, but its frame `autonomy-verdict-info.md` contradicts it (**F3**).
   - Index in `orch-role.md`: **not covered (F2)**.
   - Hub events: **not covered (F5)**.
   - `docs/overview.md:1085`: **not covered (F6)**.
7. **`IntakeState.Waiting`**
   - It is an added key written through `UpdateState`. `PATTERN-tolerant-records` holds.
8. **The agent's listing holds untrusted issues**
   - `markIntakeFiled`, `Record.Listed` and the board guard: covered.
   - The dropped `- #1` prompt assertion is still held by `internal/intakeagent/agent_test.go:108`.
9. **`appendNew` made generic; `reportWaiting`, `waitingClause`, `issueRefs`, `Record.Waiting` added; `anyUntrusted` removed**
   - All callers covered, and no reference to the removed function is left.
10. **Declared PATTERN changes**: none declared, so nothing to land.
11. **Commit trailers**: the `Loosened-Check` trailers name the changed assertions. There are no `Pattern-Departure` trailers.

**Findings**

**F1: BLOCKING, design. `contracts/orchrole/role-intake.md:27-31`, with `internal/stopclass/actions.go` unchanged**
- **Summary:** the new operator-only step (vetting an outsider's issue and importing it) has no settlement-table row, and the role text states the levels itself.
- **Rule:** `PATTERN-autonomy-table` says a role rule that leaves a step to the operator "names the row by id and points at `lym beam autonomy`, never the levels it holds at". It also says "A site whose action the table lacks gets a row with today's behaviour in the same change."
- **What the diff does:** it writes "at every autonomy level, until the operator vets it" and "never vet it yourself", and names no row. `SKILL.md:281-285` and `autonomy-kind-intake.md:3-4` leave the step to the operator the same way.
- **Effect:** `orch-role.md:99-101` gives "a step no other row covers" to the `orch-choice` row, which reads `orch, reports` at full. The table therefore gives the orch the vetting that the role text forbids.
- **Fix:** add a row reading operator at every level with `noOverride`, enforced by `role-intake.md`. `feature-note` at `actions.go:365-369` is the precedent. Then name the row in the three texts, and update the rendered table in `docs/overview.md` and the `stopclass` test.

**F2: MEDIUM, design. `contracts/orchrole/orch-role.md:48`**
- **Summary:** the role index does not send the orch to `role-intake.md` for the new steps.
- **Evidence:** the entry reads "when the operator asks for intake, and before you start one where the autonomy table gives it to you". The file now also governs a `[dobby intake]` line naming a waiting issue, and the import after the operator says it is vetted.
- **Effect:** under full autonomy the dobby starts the intake, so neither trigger fires. The orch gets the line without the rules on labels, slug and not vetting it itself. `role-triage.md` and `role-chases.md` are both indexed by their line.
- **Fix:** add the `[dobby intake]` line and the operator's vetting of an issue as triggers.

**F3: MEDIUM, design. `contracts/stencils/autonomy/autonomy-kind-intake.md:3-4`**
- **Summary:** the new instruction is rendered inside a frame that says there is nothing to do.
- **Evidence:** `rowOf` in `internal/autonomyengine/item.go` has no case for `KindIntake`, so the item always takes the info frame. `autonomy-verdict-info.md:9-11` says the item "asks you to settle nothing, and it gives you no step", and to act "only where your own role text gives you a step".
- **Effect:** the fragment then says to tell the operator the number and import once vetted. With F2 the orch may not have the role text open, so it can read the line as needing no action. That is the silence the board entry sets out to end.
- **Fix:** have the fragment point at `role-intake.md` as the role text that gives the step, or route a waiting item through the row F1 adds.

**F4: LOW, scope. `internal/boardcli/intake.go`, `import` help**
- **Summary:** two rules unrelated to vetting were cut from the help.
- **Evidence:** the base text told readers that files named under `.lym/` are deleted with their worktree, "so do not search for them". It also said "a read that cannot judge it writes nothing". Commits `97fbed50a` and `cb08c8799` say the trim was for the byte cap.
- **Effect:** the first rule survives in the board skill, and the second only in `boardcli/doc.go`.
- **Fix:** shorten the new text or the examples instead, and restore at least the first rule.

**F5: LOW, consistency. `internal/dobbyengine/intake.go:236-251` (`reportWaiting`)**
- **Summary:** the line posted with no agent writes no hub event.
- **Evidence:** `concludeIntake` records its line as `KindIntakeConclusion` (`intake.go:153`), and `startIntake` records its start (`intake.go:274`). `reportWaiting` only calls `logLine`.
- **Effect:** the hub's event record shows waiting issues when an agent ran, and nothing when every new issue waits.
- **Fix:** record an event after the post.

**F6: NIT, consistency. `docs/overview.md:1085`**
- **Summary:** the dobby paragraph ties the `[dobby intake]` line to concluding an agent only.
- **Evidence:** it reads "also concludes the intake agent with a `[dobby intake]` line and, under full autonomy, starts it on its timer". The line now also goes out with no agent, as `role-intake.md:23-24` says.
- **Fix:** add that case.

**Tool calls**
1. Search for autonomy-kind and event users, plus `handLeveledLine`: my context lacked how the module takes an intake line.
2. `stopclass/actions.go` and the overview's rendered table: the rows were not in context, and `lym beam autonomy` had refused to run here.
3. Remaining intake readers and the `intakeagent` prompt test: needed to see whether the dropped prompt assertion is still held.
4. `autonomyengine/item.go` and the other packages' intake mentions: needed for the frame an intake item gets.
5. Autonomy stencil markers, two kind fragments and a search of `orch-role.md`: needed for how the fragment is rendered.
6. `autonomy-verdict-info.md`, the `orch-role.md` index and table rules, the `feature-note` row and the base `import` help: evidence for F1 to F4.

I created no throwaway repository.
