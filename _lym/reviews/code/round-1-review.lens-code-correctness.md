```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. For each function and branch the diff adds, I ran a concrete input through the code.

**What I ran**
- `parseDigestSince`
  - `""` gives now minus 12h. Correct.
  - `8h` and `90m` give now minus the span. Correct.
  - `2026-12-02T23:00:00+01:00` converts to UTC. Correct.
  - `-8h` and `yesterday` are refused. Correct.
  - `0s` is refused with "neither an RFC 3339 time nor a duration", although it is a duration. The message is wrong but harmless (NIT, not filed).
- `digestCommand`, failure of each call:
  - `resolvePrime`, `PrimeGeometry`, `Open` and `ReadSpan` fail through `fail`. Correct.
  - When `BoardTasks` meets an unparseable board, it returns `nil, nil` silently. Finding 4.
  - An absent event file reads as an empty span, and the note says so. Correct.
- `ComputeDigest`
  - `board == nil` with an empty span gives `Entries: []` and `PredatesRecord` true. Correct.
  - An event with a slug on the board: grouped, `open` read from the board. Correct.
  - An event with a handle only, whose handle is on the board: mapped to the board's slug. Correct.
  - An event with a handle only, whose handle is not on the board: its own group, `open=false`. Correct.
  - An event with a stale slug and a live handle (after a rename): wrong. Finding 2.
  - A slug-only event, then a handle+slug event for an entry no longer on the board: the group's handle comes from whichever event came first. Finding 3.
  - An event with no entry goes to `noEntry` with `open=true`. Today's writer always gives an operator-wait post a slug, so no wrong result.
  - The `PredatesRecord` boundary: `since == Start` gives false; `since` before a trimmed `Start` gives true. Correct for a trimmed record and for a young one.
- `DigestGroup.add`, switch order:
  - A landing that carries a why goes to Landed.
  - A `severe-post` goes to Halted.
  - A `settle`, a `triage`, or any kind with a why goes to Chosen, so an `intake-close` with its reason goes to Chosen.
  - A `slack-post` that carries a why would go to Chosen, not Waiting. The writer branch's `recordSlackPost` sets no `Why`, so this is no defect today.
  - Everything else is counted in Other. Correct.
- `addWait`: a second post of the same wait replaces the first and increments Other. Events arrive time-sorted from `ReadSpan`, so the latest is kept. Correct.
- `operatorWait` against each operator post form:
  - `[operator] severe halt a k: …` matches.
  - `[operator] held a: …` matches.
  - A double space after the marker, or a tab, does not match, though the writer's `strings.Fields` would match it. Edge case, no finding.
- `digestRun`:
  - `halted · Darn-Write` gives halted / Darn-Write.
  - `running · Weave · impl` gives Weave.
  - `done`, `nil` and a hand-set word give nil.
  - Every `runfsm` state is one word. Correct.
- `RenderDigestMarkdown`:
  - An empty record gives a heading plus "holds no event". Correct.
  - A `PredatesRecord` span gives the start note. Correct.
  - A multi-line `What` or `Why` breaks the list. Finding 5.
- `writeDigestGroup` skips an empty group and prints the run row. Correct.

**Findings**

1. **MEDIUM, design.** `internal/reportengine/digest.go:129-143` (`ComputeDigest` keying the event's slug), with `add` at line 170.
   - Summary: the orch's `held`, `merge ready` and `split ready` posts never land as waits. The record's slug for those posts carries the colon the post form puts after it. That slug matches no board entry, so the post is filed under a new title-less group with `open=false` and counted in Other.
   - Evidence: `contracts/orchrole/role-autonomy.md:147,173,184` give the forms `[operator] held &lt;slug&gt;:`, `split ready &lt;slug&gt;:` and `merge ready &lt;slug&gt;:`. On the `hub-event-writers` branch, `internal/creelengine/slackpost.go` `openingSlug` splits with `strings.Fields` and returns `rest[len(phrase)]`, which is `"&lt;slug&gt;:"`.
   - Only `severe halt &lt;slug&gt; &lt;key&gt;:` yields a clean slug.
   - The digest's fixture sets the entry by hand (`digest_test.go` line 255, `Entry: beta`), so the test never meets this.
   - Fix: the digest takes the slug from the post's own text past the wait words, with the trailing `:` trimmed, or trims a trailing `:` before the board lookup. The writer's `openingSlug` should trim it as well.
2. **MEDIUM, design.** `internal/reportengine/digest.go:130-138`.
   - Summary: after a slug rename, the entry's earlier events still carry the old slug and its stable handle. `ComputeDigest` prefers the event's slug and consults `slugOfHandle` only when the slug is empty. One entry therefore splits into a title-less group under the old slug and its board group under the new slug.
   - Because the old slug is not on the board, the old-slug group's waits are dropped as not open, although the entry is open.
   - Evidence: `internal/boardengine/events.go:140-141,164-166`. A rename write records `renamed X to Y`, and every earlier event holds the handle and the old slug.
   - Fix: when the event's slug is not on the board and its handle is, use the board's slug for that handle.
3. **LOW, design.** `internal/reportengine/digest.go:111-118` (the `group` closure).
   - Summary: for an entry no longer on the board, the group's Handle is fixed by the first event of the span. Dobby events carry a slug only (`dobbyengine/events.go` `recordEvent`, `Entry{Slug: slug}`), so a span whose first event comes from the dobby shows no handle, even when a later board-write event names it.
   - An entry removed from the board can also split into a slug-keyed group and a handle-keyed group.
   - Fix: fill an empty `Handle` from a later event.
4. **LOW, design.** `internal/reportengine/digest.go:83-85` (`BoardTasks`), via `boardhistory.go:138-141`.
   - Summary: a board at the tip that does not parse reads as no entries, with no error. The digest then shows no runs and drops every wait as not open, and nothing tells the operator why.
   - Reusing this tolerance from the board-history walk swallows the error for a report whose answer hangs on the current board.
5. **LOW, design.** `internal/reportengine/digestmarkdown.go:378-391`.
   - Summary: `What` and `Why` are written into a list item as they are. An intake close reason (an outsider's issue text, carried as `Why`) or a board-write `What` that holds a newline ends the bullet. The text after it renders as a free paragraph, or as a heading when the line opens with `#`.
   - Fix: fold newlines to spaces when rendering.

Tool calls:
1. `grep go.mod` plus `git show hub-event-writers:internal/dobbyengine/severe.go`. I needed the Go version to confirm `omitzero` is honoured (it is 1.26). I also needed to confirm whether the dobby's severe post goes through the Slack relay, where it also yields a `slack-post` event; the manifest did not include the posting code.

No throwaway repository was created.
