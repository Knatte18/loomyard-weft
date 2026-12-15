# Lens review

Every lens fork returned a report; each is saved beside this file as `lens-review.lens-<lens>.md`.
No finding is disputed.

## coverage

- coverage 1, MEDIUM, landed write with an unreadable board: `fixed as proposed`.
  Card 4's `TestBoardWrites` gains the unreadable row, and card 6 names it as where that case goes.
- coverage 2, MEDIUM, `upsertFields`' label, absent-field and empty-field rules: `fixed as proposed`.
  Card 4's `TestBoardWrites` gains the fields row.
- coverage 3, LOW, the live-run dot reads `HubRun.Running`: `fixed as proposed`.
  Card 12 adds `HubRun.LiveSession`, which `readAsking` takes from the session states it already reads.
- coverage 4, LOW, a session's span in place of active time: `fixed as proposed`.
  Cards 13 and 14 state the difference and its reason.
- coverage 5, LOW, `internal/hubboard` in no shared decision: `fixed as proposed`.
  The overview gains the decision `hub-board-package`.

## row-validity

- row-validity 1, MEDIUM, card 10's helpers cannot build its rows: `fixed as proposed`.
  Card 10 declares `sessionRecordText`, which encodes a whole session record.
- row-validity 2, MEDIUM, card 11's helper cannot build its rows: `fixed as proposed`.
  Card 11 uses `landedRunWith` and `sessionRecordText` in place of `tapestryRun`.
- row-validity 3, MEDIUM, landed write with an unreadable board: `fixed as proposed`, with coverage 1.
- row-validity 4, MEDIUM, Cost panel tests hand-build a `reportengine.CostReport`: `fixed as proposed`.
  `CostFacts` holds `hubview`'s own types, `viewcli`'s `costFactsOf` maps the report,
  and the `tier1` run-panels test drives the real report for all four panels; the overview's decision follows.
- row-validity 5, LOW, `ShutdownBoundEndsARequestWhoseBodyStalls`: `fixed as proposed`.
  Card 6 states the drop and its reason.
- row-validity 6, LOW, no kept test for an orch's open: `fixed as proposed`.
  Card 6 runs the second open of the `tier1` test under the orch's strand name.

## forced-edits

- forced-edits 1, BLOCKING, undated sessions as findings break `TestComputeCost` and change `lym report cost`: `fixed as proposed`.
  Card 10 carries them in `CostReport.Undated`, and card 12's legend shows the count.
- forced-edits 2, MEDIUM, card 10's helpers: `fixed as proposed`, with row-validity 1.
- forced-edits 3, LOW, card 11's helper: `fixed as proposed`, with row-validity 2.
- forced-edits 4, LOW, no target covers the header comment of `view.go`: `fixed as proposed`.
  Card 7 edits the file, which it names no member of.
- forced-edits 5, LOW, card 8 leaves `internal/boardcli/doc.go` unnamed: `fixed as proposed`.
  Card 8 lists it under `Uses`.

## guard-reach

- guard-reach 1, BLOCKING, a create on a taken slug: `fixed as proposed`.
  Card 4 gives it an answer of its own: still a create, no revision, an editable slug and a link to the existing entry.
- guard-reach 2, MEDIUM, the baseline of `upsertFields`: `fixed as proposed`.
  Card 4 compares with the digest of each field's opening value, and the stale row has the other write change the body.
- guard-reach 3, MEDIUM, card 10's session ids: `fixed as proposed`, with row-validity 1.
- guard-reach 4, LOW, overlapping next steps: `fixed as proposed`.
  Card 4 orders them, `Unpark` first, and disables `Release` under a project's park.
- guard-reach 5, LOW, the 413 never shows: `fixed as proposed`.
  Card 4 answers 422 into the open form's message place.
- guard-reach 6, LOW, the status rule for a project cannot be reached: `fixed as proposed`.
  Card 4 drops that claim and says why.
- guard-reach 7, LOW, a whole-page swap discards a board draft: `fixed as proposed`.
  Card 4's confirm covers every request whose target is or holds a panel with a draft.
- guard-reach 8, LOW, nil `OpenBoard` and `ReadCosts`: `fixed as proposed`.
  Cards 3 and 12 state the error a nil reader gives.

## way-forward

- way-forward 1, BLOCKING, `save over it` on a create: `fixed as proposed`, with guard-reach 1.
  The stale group of `TestBoardWrites` gains the case.
- way-forward 2, MEDIUM, `save over it` reverts untouched fields: `fixed as proposed`, with guard-reach 2.
- way-forward 3, MEDIUM, a board that does not read before the write: `fixed as proposed`.
  Card 4 draws the posted form without a view, with the cause and its button to send it again.
- way-forward 4, LOW, the 413: `fixed as proposed`, with guard-reach 5.
- way-forward 5, LOW, the closing refusal names steps a board write lacks: `fixed differently`.
  Not made: rewording the refusal, since `internal/hubview#lifecycle.begin` writes one text for every action it lists, and the steps it names fit the others.
  Instead card 4 fixes the write's note, which that text quotes, to say that the write ends by itself.
- way-forward 6, LOW, the dev-mode 403 drops typed text: `fixed as proposed`.
  Card 4 draws no write control in dev mode.
- way-forward 7, LOW, a 422 to a button has no place: `fixed as proposed`.
  Card 4 shows it on the entry's row, marked `data-hold`.
- way-forward 8, LOW, a failed cost read is kept two minutes: `fixed as proposed`.
  Card 12 keeps an error for `costErrorKeep`, and the panel says that it is read again.

## Found while judging

- Card 1 named `internal/boardengine#boardView.ownerOf`, a struct field quarry does not resolve; it now names `internal/boardengine#boardView`.
- Card 6 named `internal/hubview#hardenFile`, which two build-constrained files declare; it now names the Windows file.
