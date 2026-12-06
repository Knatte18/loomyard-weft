```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the board entry and to the one `Added after Discussion` entry, and checked the reverse direction too.

**Decisions (goal points under `## Goal`, plus the added entry):**
- G1: the number of batches.
- G2: which cards each batch holds, and how many.
- G3: how long each batch and each of its agents has taken.
- G4: the tokens each batch and each agent has used.
- G5: read what Weaver and webster already record (`weaverengine`, `websterengine`, `_lym/webster/state.json`) and the usage records lym keeps per session.
- G6: draw these in the run's cell while Weave runs, and keep the figures of finished batches once they end.
- G7: add no new recording where an existing record already holds the figure.
- A1 (added, operator): a webster run gets the same view, with batches, cards and card count, time and tokens per batch and agent, and Merriam's own time and tokens.

**Changes and what they trace to:**
- C1, `overview.go` `overviewBatchLines`, `overviewAgentCells`, `overviewCardCount`, `overviewTokenCell`, `overviewTokenCount` and the new constants. These add the card count, per-batch tokens, the total on the count line and agent lines under each batch. Traces to G1 (the count line already existed), G2, G3, G4 and A1.
- C2, `overview.go` `columnWidths` and `alignedLine`, which replace the old state-width padding. Forced by C1's added columns.
- C3, `overviewweave.go` `weaverAgents`: one line per attempt, matched by strand name. Traces to G3 and G4 for Weaver.
- C4, `overviewweave.go` `websterAgents`, `batchForks`, `recoveryOutcome`, `forkNamed` and the Merriam master line. Traces to A1.
- C5, `overviewweave.go` `weaveSessions`, `transcriptFiguresOf`, `sessionFiguresOf` and the 30-second cache. Traces to G4 and G5, the token read. The cache bounds that read, so it follows from G4.
- C6, `overview.go` `overviewRun.ChildWeave`, `DobbyRunCells.childImplementer` and `sessions`, `resolveChildImplementer`, `poll(slug, now)` and `Of`. Traces to G6.
- C7, `overview.go` `overviewCmd`, where the session reader is wired. Traces to G6.
- C8, the doc changes: the doc comments in `cli.go`, the `overviewCmd` `Long` text, the `RunCells.Batches` doc comment and `docs/overview.md`. Forced by C1–C7.
- C9, `overview_test.go` rows and `overviewweave_test.go`. Forced by C1–C5.
- No change traces to nothing. The range's one commit carries no `Pattern-Departure:` trailer, and none is needed.

**Decisions and the changes that build them:**
- G1: C1.
- G2: C1. `overviewCardCount` gives the count, and the existing cards cell gives the cards.
- G3: C1, C3 and C4. Batch time comes from the state file through the existing `overviewBatchState`, and agent time from the attempt's `BeganAt`, fork records and transcripts.
- G4: C1, C3, C4 and C5.
- G5: C6 reads both state files through `weaverengine.LoadState` and `websterengine.LoadState`. The usage records lym keeps per session are never read, and tokens come from the provider transcripts instead (see finding 1).
- G6: C6 and C7. A finished batch keeps its figures because they are read again from the state files and transcripts, which both persist.
- G7: satisfied. The diff adds no writer, and the new code paths only read.
- A1: C4 and C1 (the master line before the batches, with its time and tokens).

**Findings:**

1. LOW · scope · `internal/battencli/overviewweave.go:4` and `:713`. G5 names "the usage records lym keeps per session" as the source to read, but the diff never reads them and takes tokens from the provider transcripts through `shuttleengines.RecordReaders`. The change description (`_lym/landing/summary.md`, "Design decisions", first bullet) justifies this: a usage record is written only when its session ends, it carries no link to a batch, and it sums a session's forks. With that source, G4 could not show a running agent or Merriam's per-batch split. The goal's outcome is met and G7 holds. The only gap is the source G5 names, which the diff departs from on the writer's stated grounds rather than through a recorded parent correction. Evidence: `_lym/discussion/decision-record.md:15`, and `overview.go:888` (`newWeaveSessions(shuttleengines.RecordReaders(...))`). Fix: none needed in code if the handler accepts the rationale. Otherwise the parent rules on it.

No other scope findings.

I made no tool calls and created no throwaway repositories.
