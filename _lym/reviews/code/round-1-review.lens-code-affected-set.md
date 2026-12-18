```yaml
lens: code-affected-set
outcome: reported
```

**Per change — set found — covered or not**

- `RunStatus` gains `Row`/`HistoryLen` (`relayer.go`): `beamcli/dobbyrelay.go:146` `pairRunState` (updated, doc updated) — covered; test constructors `held_test.go:82`, `relayer_test.go:578`, `dobbyengine/knockoff_relay_test.go:64`, `answerer_test.go:240` use keyed fields, zero values harmless — covered; `hibernateengine` `RunStatus` is a different type — not affected.
- `relayRecord.Steps` (`relay.go`): `takeover.go:35-112` merges only Forwards/Answerers/Held/Waits — the old module's record never held Steps, nothing owed — covered; `relayengine/doc.go:57` describes Steps — covered.
- `answererVerdict.OperatorStep` / stencil key `operator_step`: stencil `autonomy-answerer.md` documents it, `answerer_test.go:246` exercises it; no other reader — covered.
- New `settleSteps` step in `Tick`: `mailbox.go` Tick doc updated — covered.
- `Deps.Verb` now also reads/closes notes (`set-status`): `relayer.go:74` doc still says the relay "files the user note of an operator's step through it" — no longer names everything the relay does through Verb — NIT (finding 5); `boardengine/taskguard.go` `checkRelayWrite` admits a status change of a user note (user step before and after) — covered.
- Second user-note path for a question (`dobbyengine.OperatorStepNote(slug, "question-<id>")`): `dobbyengine/chaseline.go:75-78` still documents `OperatorStepNote` as the note "of a halt", "The halt is the run slug's halt haltKey" — not covered (finding 3); `dobbyengine/doc.go:343` halt case only — stays correct.
- Relay's board writes as described by rule docs: `pattern/PATTERN-run-relay.md:17` says the relay files one user note on a halt of class `operator-step`, "the one board write the board admits from its name" — does not describe the question-step note or the relay closing notes via `set-status` — not covered (finding 2); `boardengine/doc.go:444` "writes only a user note" — still true — covered.
- Orch-facing wording (`orch-role.md`): new paragraph promises lym files a note for "such a step an agent's question asks for", but the relay files one only on an answerer escalate verdict naming `operator_step` (`answerer.go:343-346`); raddle questions (`answererMaySettle`), deadline/unreadable verdicts, refused replies and relays with no answerer file none — partly covered (finding 1). The unchanged orch rule at `orch-role.md:395-396` still tells the orch to keep such a step on the board as a user note — with lym now filing one, nothing tells the orch not to file a second — not covered (finding 4).
- Hub-event texts "filed the user note"/"closed the user note": no parser reader — covered.
- Commit message: `Root-Cause:` trailer names the answerer's missing hand-on case, which the diff changes (stencil) — holds; claim about the question stall holds (relay holds the question with a Fallback, so `isOpenQuestion` counts it and the question stall chases it). No `Pattern-Departure:` trailer; no declared PATTERN changes — nothing to check.

**Findings**

1. LOW — consistency — `contracts/orchrole/orch-role.md:200` — the orch is told lym files a user note for every operator step an agent's question asks for, but the relay files one only when the answerer escalates with `operator_step` set (`internal/relayengine/answerer.go:343-346`); raddle questions, deadline/unreadable verdicts and refused replies hand the question on with no note, so the orch is told a note stands when none does. Evidence: `answerer.go:209-213`, 348-353, 450-452.
2. LOW — consistency — `pattern/PATTERN-run-relay.md:17` — the background still describes the relay's only board write as the user note of a halt of class `operator-step`; the diff adds a user note for an asked step (`stepnote.go:fileStepNote`) and a `lym board set-status` close (`usernote.go:closeUserNote`) that it does not describe. Evidence: `PATTERN-run-relay.md:17`, `usernote.go:516-535`.
3. LOW — consistency — `internal/dobbyengine/chaseline.go:75-78` — `OperatorStepNote`'s doc says it builds the note slug of a halt from the halt's key, but `stepnote.go:38` now calls it with `question-<id>` for a question's note; the doc is stale. Evidence: `chaseline.go:75-79`, `stepnote.go:255-258` (diff).
4. LOW — consistency — `contracts/orchrole/orch-role.md:395-396` — the orch rule still tells the orch to keep a step only the operator can take on the board as a `user` note, while the new paragraph (198-202) says lym files that note for an asked step; nothing exempts the orch, so it may file a duplicate note for the same step. Evidence: `orch-role.md:395-396`, `orch-role.md:200`.
5. NIT — consistency — `internal/relayengine/relayer.go:74` — `Deps.Verb`'s doc says the relay files user notes through it; it now also reads notes and closes them with `set-status`, which the doc does not name. Evidence: `relayer.go:72-75`, `usernote.go:516-535`.

Tool calls:
1. grep for `RunStatus{` constructors, `Deps.Verb` doc, relayengine doc.go board lines and `operator_step` readers — the manifest did not cover callers of the changed type/key.
2. grep for readers of the relay's hub-event text, record docs, takeover record merge, PATTERN text on user notes, board/dobby doc lines — documents/merges of the changed record and writes the manifest lacked.

No throwaway repositories created.
