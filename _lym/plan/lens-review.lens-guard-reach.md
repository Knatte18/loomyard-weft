```yaml
lens: guard-reach
outcome: reported
```

Task: review the plan through the guard-reach lens, checking whether each guard can occur and whether its site recurs unguarded.

**Findings**

1. **BLOCKING. Card 4, "Answers", the stale-refusal branch on `create`.** The 409 branch also fires for a create whose slug is taken, and its recovery then hits another guard.
   - With an empty revision on an existing task or note, the board returns a `*StaleEntryError` with `Fresh` set (`internal/boardengine/expect.go`, `internal/boardengine#Board.checkExpected`, the "already exists" message).
   - Card 4 answers every stale refusal by giving the form the fresh revision and offering `save over it`. The form's op is `create`, and the same card refuses a revision on a create, so the button can only answer 422.
   - If it were posted as an edit instead, it would overwrite an unrelated entry.
   - The card needs its own answer for a create collision: keep the text, take no revision, and offer another slug.

2. **MEDIUM. Card 4, `upsertFields`: "sends only what changed while the revision still matches, as the old page did".** The comparison has the wrong baseline in the state after a 409.
   - The old page compared each field with the value the form was opened with (`internal/boardengine/board.html`, `editFields` against `form.initial`). A resend after a stale refusal therefore carried only the operator's own changes.
   - The plan compares with the current view. After the 409 the form holds the fresh revision, so the revision matches. Every field the operator never touched then differs from the fresh entry and is sent.
   - `save over it` thus reverts the other session's change to the body or brief, although the operator edited only the title. The planned stale row changes only the title, so it would not show this.

3. **MEDIUM. Card 10, the guard "a session id already counted is skipped".** The fixtures the card names trip this guard on every session.
   - `internal/reportengine#roleSessionText` and `#sessionText` both write the constant `"session_id":"s"` (`internal/reportengine/cost_test.go`). `roleSessionText` also writes no `started` or `ended`, so its sessions are undated.
   - With the helpers under `Uses`, only one session would be counted, or none would get a day. The test cannot tell the duplicate on the live branch from any other session.
   - The card should list a helper that takes an id and stamps.

4. **LOW. Card 4, "The forms", the next-step button.** The conditions overlap, and one choice always ends in a refusal.
   - A parked draft matches both "`Release` on a draft" and "`Unpark` on an entry parked itself", and a parked note matches both `Promote` and `Unpark`. No precedence is stated.
   - A `Release` on a parked draft, or on a draft in a parked project, is always refused by `internal/boardengine#checkParkedReleases`.

5. **LOW. Card 4, the 413 for a form over `maxBoardFormBytes`.** The guard is reachable, but the page never shows it.
   - The `htmx-config` in `internal/hubview/templates/frame.html` swaps only 409, 422, 403 and 2xx/3xx answers. A 413 falls to `[45]..`, which does not swap and counts as an error.
   - `internal/hubview/static/view.js` then shows "The server does not answer" on `htmx:responseError`, which is false. Answering 422 would reach the form.

6. **LOW. Card 4, "a status write on a note or project … stay refused".** The project half cannot be reached.
   - `BoardView.Entries` leaves projects out (`internal/boardengine#buildView`), so `entryOf` finds none.
   - The carried-over rule then returns the `staleView` "was removed" (`internal/boardserve#Server.setStatus`), a 409 that says a standing project is gone. The card's claim does not match the code it carries over.

7. **LOW. Card 4, the `view.js` confirm before a panel with a draft is replaced.** The same loss recurs on a path the guard does not cover.
   - It guards a request from inside the panel that would replace that panel. The filter links of the other panels swap the whole page with `hx-target="body"` (`internal/hubview/templates/runs.html`, `inbox.html`, `gateruns.html`).
   - In an operator's own layout that tiles `board` beside one of them, such a click discards an open board form with no question.

8. **LOW. Cards 3 and 12, the nil `OpenBoard` and `ReadCosts` readers.** The stated nil state never reaches a panel, and the one that does has no stated meaning.
   - Both are "nil for a hub that cannot be read", but `internal/hubview#Server.lookupHub` already refuses a hub with a `Cause` before any panel renders.
   - A readable hub with a nil reader does occur, through card 12's nil cache and the hand-built hubs of `internal/hubview_test#TestServer`. The cards do not say what `Hub.board` and `readCosts` return then, while `Hub.runs` and `Hub.records` do.

**Guards**

| Guard | Reachable |
|---|---|
| Card 3: unreadable board, 404 of the file route | yes |
| Card 4: missing revision, revision on a create, unknown op, park with both or neither field | yes, by a hand-made post |
| Card 4: park into a project that is not parked | yes |
| Card 4: stale revision, removed entry | yes; recovery is wrong for `create` (1) and for untouched fields (2) |
| Card 4: status write on a note | yes |
| Card 4: status write on a project | no (6) |
| Card 4: edit that changes nothing | yes |
| Card 4: closing server | yes, while another action holds the exit |
| Card 4: board unreadable after a landed write | yes |
| Card 4: 413 | yes, but not shown (5) |
| Card 4: dev-mode 403 | yes, in `ServeHTTP` |
| Card 4: refresh hold | yes |
| Card 4: confirm before replacing a draft | yes, with an unguarded path (7) |
| Card 5: layout the hub lacks | yes, with a `view.layouts` of its own |
| Card 6: run agent, `--board-path`, unknown `serve` | yes |
| Card 9: server outside `internal/hubview`, none inside it | yes |
| Card 10: undated session, undecodable live usage, repeated id | yes; the fixtures trip the last one (3) |
| Card 12: unknown window value, cost read error | yes |
| Card 12: nil reader | not in the stated state (8) |
| Card 13: no run picked, tag outside the window, unknown cost, zero size | yes |

I made no further tool calls.
