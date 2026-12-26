---
round: 2
focus:
  - "internal/boardengine/replay.go, replayRun.changeEntry, with settleChore and checkChoreLabel in internal/boardengine/chore.go: when a local commit clears recur on a chore and origin changed that chore's labels meanwhile, does the replayed change land with a valid type and no chore label, and does the chore stop filing? Do the other merge directions of recur, recur_type and labels between two machines keep an entry that passes the write check?"
  - "internal/boardengine/recurschedule.go, recurPeriodStart, recurKeyStart, recurOwed and nextRecurFiling: in a zone whose clock change skips midnight (America/Santiago, 2026-09-06), with and without recur_at, is each period filed exactly once, and does a check with nothing owed leave the board unwritten?"
  - "Surfaces that read the vocabulary's types now that chore is one (GitHub issue import and fold in internal/boardengine/intake.go, raddle TypeLabels in internal/loomcli/raddlecontext.go, the type select in internal/hubview/boardforms.go): does each offer or accept chore only where the board would take it?"
---

The entries name where the diff's chore type and filing times meet merge, calendar and caller paths.
