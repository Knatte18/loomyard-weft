---
format: 5
approved: false
language: go
---

# Plan: Move the halts and full cells, add cell overrides every Decide caller resolves, and show the resolved table

The settlement table in `internal/stopclass` moves the `accept-held`, `scope-note` and `queue-move` cells, gains the `blocking-escalate` row, the `reports` flags, a per-row unread verdict and an enforcement field.
The operator overrides single cells under `beam.autonomy_cells`, resolved per cell over the beam chain and the prime's Bolt file; `stopclass.Decide` answers the resolved cell for every caller.
The Bouncer's one hook splits in two, the circling refusal names an override, an unread place or an unread level, and the resolved table shows in `lym beam autonomy`, the overview block and the Bolt page `AUTONOMY.md`.
The orch's prose names rows instead of levels, and the glossary and `PATTERN-autonomy-table` follow.

## Card Index

1 — cells-key-name — declare `beamsetting.AutonomyCellsKey`
2 — blocking-escalate-row — add the `blocking-escalate` row to the table
3 — bouncer-hooks-split — split the Bouncer's `FullAutonomy` hook into `blocking-escalate` and `accept-held` hooks; the extra round reads the hard-cap fact
4 — decide-takes-a-reading — `Decide` takes a reading with overrides and unread places, and every caller passes one
5 — autonomy-cells-config — add `beam.autonomy_cells` to the beam module, its value check and the landing-notice skip
6 — autonomy-cells-resolver — resolve the overrides per cell over the beam chain and the prime's Bolt file
7 — readers-carry-the-reading — hubgeom's readers return the reading, and the callers of overridable rows get it
8 — cells-move — move D2's cells and set D3's reporting flags
9 — row-enforcement — each row declares `code` or the text that holds it, held by a scan test
10 — circling-ways-forward — the held accept's refusal names an override, an unread place or an unread level
11 — cells-write-guard — refuse a task strand's worktree-layer write of the key
12 — resolved-autonomy-table — `lym beam autonomy` and its JSON show the resolved table with the enforcement column
13 — autonomy-page — the board render writes `AUTONOMY.md` and the README links it
14 — prose-names-rows — the orch role, board policy and autonomy stencils name rows and drop the level change
15 — glossary-docs-pattern — D12's glossary lines, the overview's Autonomy prose and the PATTERN text

## Shared Decisions

- The reading.
  `stopclass.Reading` holds the level, whether it read, the overrides read with it (verdict and source per `Cell`), the overrides refused and the places that did not read.
  `Decide(action, reading)` answers: the row's unread verdict when the level did not read; the shipped cell for a cell closed to overrides; the narrowest allowed verdict while a place is unread; an allowed override; else the shipped cell (D9).
  `AllowedOverrides` is the one statement of D8's allowed sets; the config check, the lookup and `Decide` all ask it.
- Callers of closed rows.
  A caller that asks only rows closed to overrides builds its reading from the level it reads, since `Decide` answers such a row's shipped cell under any reading; that is the resolved cell, and no caller applies an override itself (D9).
  The callers of the overridable rows `accept-held`, and of the rows `rowOf` maps in the autonomy module, take the reading from hubgeom's readers (card 7).
  Every current `Decide` site moves to the new signature in card 4.
- Order.
  The Bouncer's hooks split (card 3) and the readers carry the reading (card 7) before the cells move (card 8), so no card leaves the Bouncer accepting over BLOCKING at `full`, and the tests that pin a held path at `full` switch to an `accept-held@full` override in the same card that moves the cell.
  The enforcement scan (card 9) follows card 3, the first card where Go references `blocking-escalate`.
- The hard-cap fact.
  The escalation record gains `at_hard_cap`, which `ExtraRoundOpen` reads in place of the operator-alone mark; a record an older build wrote reads its `awaits_operator` mark as at the hard cap.
- Which places the lookup reads.
  A beam's place is one neither a board entry's nor the prime's, as `isBeamMergeTask` reads a chain, so the lookup reads beams' tracked files and the prime's Bolt file and never a task's, a ParentOf head's or a board entry's values (D8); a ParentOf parent absent from this machine is an unread place through a chain field only the lookup reads.
- The key's guards.
  The Guard category closes `beam.autonomy_cells` to the local layer, to a board entry's `run_settings` and to run profiles; the default layer keeps the hub-write guard; card 11 refuses a task strand's worktree-layer write.
  The override check runs on writes alone, through the beam module's `CheckResult` hook, which also refuses a write over a file already holding a disallowed override; a runtime load passes over the key, and the lookup reads a refused cell as unset (D8).
  A refused override's way forward names the write that lands in its own file: `--layer default` from the prime for the Bolt file, the beam's worktree for a beam's file.
- The tier0 budget.
  The cards' tier0 estimates sum to about 1.4 seconds of the plan's 60: card 2 under 0.1, card 3 under 0.2, card 4 under 0.3, card 5 under 0.05, card 6 under 0.2, card 8 under 0.15, card 9 about 0.1, card 10 under 0.1, card 12 under 0.1 and card 13 under 0.1.
- The Constraints' reading of PATTERN-autonomy-module: the role text stays the same at every level and names rows (card 14), in place of rendering resolved cells into the role.

## PATTERN changes

- `PATTERN-autonomy-table` — changes: Deciding what an autonomy level lets lym or the orch do without the operator: only `stopclass`'s settlement table and the cell overrides it allows; Go asks the resolved cell, the overviews render it, the orch reads it through `lym beam autonomy`. (test)
