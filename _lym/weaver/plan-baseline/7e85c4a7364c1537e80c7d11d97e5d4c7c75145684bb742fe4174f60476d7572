# Card 2 — batch-parent-waits

**Create:**
- `plan:internal/runplan#ParentWait` -> `type ParentWait struct`
- `plan:internal/runplan#BatchState.OpenParentWait` -> `func (b *BatchState) OpenParentWait(now time.Time)`
- `plan:internal/runplan#CarriedParentWaits` -> `func CarriedParentWaits(prior *BatchState, now time.Time) []ParentWait`
- `plan:internal/runplan#TestParentWaits` -> `func TestParentWaits(t *testing.T)`

**Edit:**
- `internal/runplan#BatchState`
- `internal/runplan#BatchState.MarkTerminal`

**Extends:**
- `internal/runplan/doc.go`

**Intent:**
Give a batch record a durable list of its waits on the run's parent, so a report can time them.
Today a batch recorded `waiting` keeps no time of when it began or stopped waiting.

- `ParentWait` is one wait: `From` and `To`, RFC 3339 UTC strings, JSON keys `from` and `to`, `to` omitted while the wait is open.
  The strings follow `BegunAt` and `EndedAt`, the record's other times.
- `BatchState` gains `ParentWaits []ParentWait`, JSON key `parentWaits`, omitted when empty, oldest first.
  Its comment says each record that replaces the batch's carries it, as `ParentAnswers` is carried.
  A record written before the field existed has none.
- `OpenParentWait` appends a wait opened at `now` in UTC.
  When the last wait is still open it does nothing, so recording a batch waiting twice opens one wait.
- `CarriedParentWaits` returns a copy of `prior`'s waits with an open last wait closed at `now` in UTC; nil for a nil `prior` or one with none.
  The copy leaves `prior` unchanged.
- `MarkTerminal` sets `b.ParentWaits` to `CarriedParentWaits(b, now)`, so a batch that ends while waiting holds no open wait.
- `doc.go` gains one sentence on a batch record's parent waits: opened when the batch is recorded waiting and closed when it resumes or ends.

The fields are written only by the implementers' own verbs, cards 3 and 4.
`State` loads through each implementer's existing loader, which keeps unknown keys tolerated, so an older state file loads with no waits.

Test, tier0, in package `runplan`:
`TestParentWaits` is one table over `OpenParentWait`, `CarriedParentWaits` and `MarkTerminal` with literal times:
an open on no waits adds one open wait;
an open while the last wait is open keeps one wait;
an open after a closed wait adds a second;
a carry closes an open last wait at `now` and leaves `prior`'s list unchanged;
a carry of closed waits returns them equal;
a nil `prior` carries nil;
`MarkTerminal` on a waiting batch closes its open wait at its `EndedAt`.
It adds under 0.1 s to one `tier0` run.

**ImpactSummary:** `runplan.BatchState` gains one carried field and two helpers; `MarkTerminal`'s callers in both implementers now also close an open parent wait, with no signature change.

**Commit:** 2: a batch record keeps its waits on the run's parent
