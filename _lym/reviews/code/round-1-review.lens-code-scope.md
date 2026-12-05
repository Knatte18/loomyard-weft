```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the goal points and Added-after-Discussion entries it builds, and each of those to the changes that build them.

**Goal points (board entry, Takes line):**
- **G1.** Knock-off replaces severe halt in code, stencils, orch role files, docs and the glossary line.
- **G2.** The Slack and relay line opens `[operator] knock-off &lt;slug&gt;:`. Its producer and every parser change together.
- **G3.** The closed classes stay as the classes that make a knock-off.
- **G4.** Persisted names change only with readers that take the old name too: the state key `severe`, and the event kind and action `severe-post`.
- **G5.** D7: at `full` the orch takes an `orch` cell, and a board call no row names, and reports it afterwards, never proposing it. The `profile-or-project` text covers taking an entry out of a project.

**Changes and what they trace to:**
- **C1.** dobbyengine identifier, comment and log renames: `knockoff.go`, `loop.go`, `runstall.go`, `stopstall.go`, `gatehold.go`, `piecer.go`, `config.go`, `keynames.go`, `doc.go` and `template.yaml`. This includes the reminder line `knock-off &lt;key&gt; open for` in `waitreminder.go`. Traces to G1. The non-test edits in `runstall.go`, `stopstall.go`, `waitreminder.go`, `loop.go`, `piecer.go`, `config.go` and `gatehold.go` are renames only; they change no behaviour.
- **C2.** dobbyengine `knockOffPrefix`, `knockOffHaltLine` and `stallPostLine` produce the line. Traces to G2.
- **C3.** slackengine `KnockOffPhrase` and `KnockOffPrefix`, `knockOffHeader`, the file rename, and the `doc.go`, `inbound.go` and `outbound.go` comments. Traces to G2 and G1.
- **C4.** creelengine `slackKindPhrases` reads `{"knock-off"}`. Traces to G2.
- **C5.** reportengine `operatorWaits` and the `KindKnockOff` case, `doc.go`, and the long help in reportcli. Traces to G2 and G1.
- **C6.** hubevents `KindKnockOff`, the `legacyKindKnockOff` decode in `UnmarshalJSON`, and `importance.go`. Traces to G4.
- **C7.** dobbyengine `RunState.KnockOff` under `knock_off`, `LegacyKnockOff` under `severe`, and `adoptLegacyKnockOffs` in both `ReadState` and `UpdateState`. Traces to G4.
- **C8.** stopclass `ActionSeverePost` becomes `ActionKnockOff` ("knock-off"), `knockOffHaltAtRow`, and the level and verdict comments. Traces to G1 and G4. The action name is persisted nowhere: no `stopclass.Action(` conversion and no `json:"action"` field carries it.
- **C9.** stopclass `ActionProfileOrProject` comment and row text gain "or take it out of a project", and the row still counts only on autonomy or a triage key. Traces to G5.
- **C10.** `role-autonomy.md` and `orch-role.md` renames: section "Knock-offs", the relay openings, and "a third halt at a row is a knock-off". The closed class list is unchanged. Traces to G1, G2 and G3.
- **C11.** `role-autonomy.md` additions: under the `orch` cell, "At `full` you take it without asking … never propose it", plus "A board call no row names is yours at `full` the same way"; and under Releasing notes, "At `full` the same holds for every other board call…". Traces to G5.
- **C12.** `docs/overview.md`: renames, the D7 sentence, and the table rows for `profile-or-project` and knock-off. Traces to G1 and G5. The table rows are forced by the renderer test that keeps the block equal to the renderer.
- **C13.** heddleengine `glossary.md` knock-off line. It carries the required wording, including "Never: severe halt, critical halt, blocker", and adds a clause on the closed classes. Traces to G1 and G3.
- **C14.** orchengine `autonomyLines`, beamsetting level comments, and beamcli `knockOffDeps` with its wiring and comments. Traces to G1.
- **C15.** Test renames and expectations in dobbyengine, slackengine, creelengine (`HalfPhrase` moved to `[operator] merge fix-login`), reportengine, sheddriver, slackcli, beamcli and stopclass, plus the two test-fix commits. Forced by C1–C9. Net of both fix commits, the test strings equal the base strings with only the phrase swapped.
- **C16.** New test cases in `state_test.go` (legacy `severe` key) and `hubevents_test.go` (a `severe-post` line decodes). Forced by C6 and C7.

**Goal points and the changes that build them:**
- **G1:** C1, C3, C5, C8, C10, C12, C13 and C14.
- **G2:** C2, C3, C4 and C5.
- **G3:** C10 and C13.
- **G4:** C6, C7 and C8.
- **G5:** C9, C11 and C12. The acceptance criterion is met at `contracts/orchrole/role-autonomy.md:17-18` and `:192-193`.

**Added-after-Discussion entries and the changes that build them:**
- **The knock-off naming entry:** C1–C14, the same as G1–G3.
- **D7 stands:** C9, C11 and C12.
- **The rest** (the frame, D5/D6, D9 out of scope, the notes skip flag, the D1 piecer, D3 actors, D4 piecer then arbiter, D5, D6, the D8 digest twice, the D9 seating): none in this range. The board entry's Takes line, which these entries do not amend for this part, does not ask this part for them. The piecer, the lym-settle events and the digest already exist at the review base, for example `piecer.go` and `reportflush.go`. So the gap is no finding.

**Packages the entry lists that the diff leaves untouched:** shedadapters, retroengine, retrocli and `contracts/stencils/retro`. Each of their `severe` hits orders by severity ("most severe first", `severityOrder`, "silent and severe"). None names the stop concept, so G1 asks nothing of them. The list carries estimates ("about N changed lines"), not obligations. No finding.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point is built.

Tool calls: none.
