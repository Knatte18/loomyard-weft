```yaml
lens: code-scope
outcome: reported
```

Task: trace every change in the diff to the decisions that ask for it (lens code-scope). Every change traces to a decision or is forced by one that does, and I raise no scope findings.

## Per change

| # | Change | Traces to |
|---|---|---|
| 1 | `ChoreType`, its description, `withBuiltInType` in `config.go`, letter C and the clash refusal through `validateTypeLetters` | Type |
| 2 | `checkChoreLabel`: refuses a chore with no `recur`, or on an entry that is no note | Type ("a chore always has a `recur`") |
| 3 | `settleChore` in `Load`, `patchedEntry`, `newEntry` and the replay | Move; the write paths trace to Type |
| 4 | `recur_type`, `choreTaskLabels`, the `choreTaskType` fallback, the former type restored when `recur` is cleared | Forced by Type and Filed tasks: a task cannot carry the chore label, and the motif-reason rule depends on the type |
| 5 | `notesTypeOrder`, the `chores:` group in `text.go`, `choreColumns` in the hub view | Group |
| 6 | `recur_filed_at`, `Recurrence`, `recurrenceOf`, `nextRecurFiling`, and the text in the list, README, view and hub view | Line, and the added entry |
| 7 | `recurHeld` with "next none once it is done", "while it is parked" or "until its goal is reached" | Forced by Line: such a chore has no next filing to show |
| 8 | `recur_at`: parsing, stored form, refusal with its forms, payload key, `checkNotePayload` | Added entry |
| 9 | `recurOwed`, `recurClock`, `lastRecurPeriodStart`, local period, make-up of a missed time | Added entry |
| 10 | `recur_set` and `stampRecurSet` | Forced by the added entry: a newly chosen time must not file for a time already past |
| 11 | `recur_at` and `recur_type` in `recurGuardedFields` | Added entry (operator or orch only) |
| 12 | `recur_text` and `recur_next` in `lym board get` | Added entry ("returns both") |
| 13 | The `chore` field, its stamp, and its display in the list, README, view, `board.html` and the hub view detail | Filed tasks |
| 14 | `renameSlug` follows `chore` | Forced by 13 |
| 15 | New rows in `replayFields`, and the vocabulary passed to `parseReplayBoard` | Forced by 3, 6, 8 and 13 |
| 16 | Triage spec and board-tidy stencil name the chore | Triage |
| 17 | Entry-types spec, notes policy spec, `ly:board` skill, both glossaries | Texts |
| 18 | `picklists.go` help, `boardcli/doc.go`, `boardengine/doc.go`, `docs/overview.md`, `docs/hub-view.md`, the comment in `dobbyintake.go` | Forced docs |
| 19 | Trimmed wording in the `upsert` help ("clears it" to "clears") | Forced by 8: `cli.go` stays at exactly its ratchet of 1415 lines, and `internal/helplint` caps help text size |
| 20 | Moves into `runlines.go`, `labels.go` and `brieftask.go`; two ratchet entries dropped | Forced by PATTERN-file-length: both files stood at their ratchet, so they could not grow. They now hold 994 and 920 lines |
| 21 | Test changes in the config, recur, replay, view, hub view and verb tests | Forced by the changes they cover |

## Per decision

| Decision | Built by |
|---|---|
| Type | 1, 2, 3, 4 |
| Move of what exists | 3 |
| Group | 5 |
| Line | 6, 7 |
| Filed tasks | 4, 13, 14 |
| Triage | 16; the existing `recur` checks in `noteTriaged` and `skipReason` still hold in code |
| Texts | 17 |
| Who may set `recur` stays as it is | No change to who may set it; 11 extends the same guard |
| Added: chosen filing time | 6, 8, 9, 10, 11, 12 |

## Findings

None.

Two readings I judged and did not raise:

- **Next filing after a changed time:** the added entry says a change files nothing for a period that already has its task, and also that "the next filing is the next chosen time". The diff goes to the chosen time in the next period with no task (`internal/boardengine/recurschedule.go:211`, tested at `internal/boardengine/recur_test.go:96-103`). That follows the first clause, and one task per period is what the slug's period key allows.
- **Last filing of a moved chore:** it shows the period key, such as `last 2026w51`, until the chore files again (`internal/boardengine/recurschedule.go:246`). The old record holds no date, and the entry asks for one to be stored only from a filing on.

## Tool calls

1. `internal/boardcli/help_test.go`, the line counts of `cli.go`, `render.go` and `store.go`, and the "dossier" lines of `orch-role.md`: my context lacked the reason for the help trims and the sizes after the moves.
2. A search of `internal/helplint`: to confirm that a cap on help text exists.

I created no throwaway repository.
