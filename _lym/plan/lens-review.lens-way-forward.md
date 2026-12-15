```yaml
lens: way-forward
outcome: reported
```

Task: review the plan's refusals, stops and recovery steps through the way-forward lens.

1. **BLOCKING, card 4 "Answers" (D12's 409 answer): `save over it` cannot succeed on a `create` whose slug exists.**
   - The board refuses such a create with a `*StaleEntryError` that carries the fresh entry (`internal/boardengine/expect.go:66-68`), so `staleEntry` reads it as stale.
   - Card 4 then gives the form the fresh revision and offers `save over it`. It also keeps the rule that a create carrying a revision is refused (`internal/boardserve/write.go:112-114`), so that button always answers 422.
   - The board's own way forward is "pick another slug, or edit the existing entry", and neither offered button leads there.
   - Fix: for a create, keep the form with no revision and an editable slug, offer a link to the existing entry's edit form, and leave out `save over it`. Add the case to the stale group of `TestBoardWrites`.

2. **MEDIUM, card 4 `upsertFields`: `save over it` reverts fields the operator never touched.**
   - The card sends what differs from the current entry "as the old page did". The old page compared each field with the form's opening values (`form.initial` in `editFields`, `internal/boardengine/board.html`).
   - An edit form posts title, brief, body and labels together. If another session changed the body while the operator changed only the title, the recovery save with the fresh revision writes the old body back.
   - The planned stale row changes titles only, so it would not see this.
   - Fix: post each field's opening value or digest, and send only the fields the operator changed. Extend the stale row with a body changed by the other write.

3. **MEDIUM, card 4 "Answers": no recovery is stated when the board cannot be read before the write.**
   - `upsertFields`, `promoteNote` and `setTaskStatus` all take a `BoardView`, so `OpenBoard` or `View` can fail first. The card covers only a read that fails after a landed write.
   - "Any other refusal" promises the posted text over the form, but `boardFormOf` needs the view that just failed. The panel would show only the read error, and the typed text would be lost.
   - Fix: draw the posted values without a view, marked `data-draft`, with the cause and a resend button.

4. **LOW, card 4 "The route": the 413 answer never reaches the operator and shows a wrong next step.**
   - The frame swaps only 409, 422, 403 and 2xx/3xx answers; any other 4xx is an error with no swap (`internal/hubview/templates/frame.html`, `htmx-config`).
   - `htmx:responseError` then shows "The server does not answer. Run `lym view open`" (`internal/hubview/static/view.js`), which does not help with an oversized body. The card names no way forward for the 413 either.
   - Fix: answer 422 with the cap named, in a place that leaves the form standing.

5. **LOW, card 4 "The action hold": the closing refusal names steps a board write does not have.**
   - `lifecycle.begin` tells the operator to end each listed action "with the end action on its item, or end the process the note names" (`internal/hubview/lifecycle.go`).
   - Board writes now join that list. They have no end action and no child process, and the card does not say what their note reads.
   - Fix: state the note's text, and word the refusal so a board write is only waited for.

6. **LOW, card 4 dev mode: the 403 replaces the Board panel and drops the typed text.**
   - The forms swap the whole panel and the frame swaps a 403, so `devPostRefusal` (`internal/hubview/dev.go`) overwrites the panel as plain text.
   - Fix: draw no write controls on a dev-mode server, or disable them with that text as the tooltip.

7. **LOW, card 4 "Answers": a 422 to a button with no form has no stated place.**
   - `Release`, `Draft`, `Promote`, `Unpark` and the queue buttons can be refused by board rules, such as `checkParkedReleases` or `moveTarget`.
   - The card puts a 422 "over the form" and describes the formless case only for a stale refusal.
   - Fix: say that it shows on the entry's row, marked `data-hold`.

8. **LOW, card 12 "The reader": a failed cost read names no next step, and a retry cannot succeed for two minutes.**
   - `costCache` keeps errors for `costKeep`, and the panels show the bare error. `reportengine.Open` fails when origin cannot be listed (`internal/reportengine/source.go`, `fabricengine.RecordsArchiveTags`), so a short network loss blanks all four panels after the cause is gone.
   - Fix: keep an error for a shorter time, or keep showing the last good answer, and say in the panel when it is read again.

I made no further tool calls.
