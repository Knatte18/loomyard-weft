```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff changes through concrete inputs.

**Per function or branch: the case I ran, and whether it is correct**

- **`walkTagHistory`, history of 0 commits below the tag.** Page 1 asks for 64 and gets 0. `commits[0:]` is empty, 0 < 64, so it returns nil. Correct.
- **`walkTagHistory`, history of exactly 64.** Page 1 gets 64, none match, 64 is not below 64, so `visited` becomes 64. Page 2 asks for 128 and gets 64. `commits[64:]` is empty, 64 < 128, so it returns nil. Each commit is visited once, and it ends where the old loop ended. Correct.
- **`walkTagHistory`, 100 commits with a match at 70.** Page 1 visits 0–63. Page 2 visits 64–69 and stops at 70. The old loop re-read commits 0–63 on page 2; none of them matched, so the result is the same. Correct.
- **`walkTagHistory`, `Log` error on page 2.** The error is wrapped and returned, as before. Correct.
- **`taskCommitBelow`.** A commit that both opens the pair and carries a trailer takes the `openedAt` branch first, in the same order as the old code. Opening found with no trailer gives `{openedAt}`. A trailer above the opening gives `{task, found}`. History ending first gives the zero search. Correct.
- **`earliestLanding`, history ends before the opening.** `opened` is zero, so it returns zero and the caller reads the whole history. Correct.
- **`earliestLanding`, opening found, no trailer.** Returns the opening time. Correct.
- **`earliestLanding`, opening at hour 100, newest trailer task T, T committed at hour 90.** `task` holds the newest trailer, the same one `taskCommitBelow` picks. `Code.Log(T)` returns hour 90, so it returns hour 90. Correct.
- **`earliestLanding`, T not in the code repository (`Log` errors).** Returns `opened`. `landingOfTask` swallows the same error and cannot map T by its tree, but its parent match still maps a merge whose parents name T. A merge is committed after T, and normally after the opening too. Correct.
- **`earliestLanding`, T's tree equals an older parent-branch commit.** Example: an empty task commit, or a task that leaves the base tree unchanged, landed off the first-parent line. `landingOfTask` falls back to the oldest chain commit with that tree, which can sit before both T and the opening. The unbounded join maps it there; the bounded join drops it, or maps a later commit with the same tree. This contradicts the doc's claim "a time before which the landing join maps no commit to run". See finding 1.
- **`earliestLanding`, walk error.** Returns (zero, err) and the caller returns the error. Correct.
- **`ListLanded` fold, two derived tags with floors at hours 100 and 90.** Since becomes 90. Correct.
- **`ListLanded` fold, the first floor is non-zero and a later one is zero.** It resets Since to zero and breaks, so the whole history is read. Correct.
- **`ListLanded` fold, `only` empty.** Since stays zero, so the behaviour is unchanged. Correct.
- **`ListLanded` fold, the slug's own tags.** Each is committed after its pair's opening, so after the floor, and the Since filter in `selectRuns` (`runs.go:155`) keeps it. `previous` is computed before that filter, so it is unaffected. Correct.
- **`ListLanded`, an unknown slug.** It reads no tag and returns an empty list. `runsOfSlug` then refuses the slug, as before. Correct.
- **Time join under the floor.** The owner window opens at the newest checkpoint after the previous tag. The floor equals the pair's opening, which is earlier than or equal to that checkpoint when the checkpoint belongs to the current pair. Exception: a pair of the same slug was abandoned with no archive tag, and the current pair wrote no checkpoint. Then the window opens at the abandoned pair's checkpoint, before the floor, and the first unclaimed commit can fall below Since. See finding 2.
- **`assemble` / `slugsLackingLabels` and the Since boundary.** A landing at exactly the floor is not `Before(Since)`, so it is kept. Correct.
- **`readLandings` skips `readOlderLabels` under `joinOnly`.** This only leaves `olderLabels` empty, which affects `Kind` and the "no board commit holds an entry" finding. `ListLanded` reads only `Tag`, `Commit` and `Committed`, so the joined commit is unchanged. Correct.
- **`Compute` with `joinOnly` and `batten` nil.** The only consumer is `readSources`, which is gated. `applyRun` reads `row.battenSnapshots`, which is empty, so it is safe. `computeOrchSettles` goes through `latestBattenHistory`, which returns nil on empty snapshots (`timingwaits.go:215`). `markAbsentSegments` has an empty union, so it never writes into the nil `Segments` map. `fillRepairs` is nil-safe. Correct.
- **`selectRuns` / `readSources` when not `joinOnly`.** Findings keep the order batten, wakes, stops, settles, rounds. `LLMSteps` starts as `{}` and `readRounds` reassigns it (`rounds.go:262`) as before. On an error the row is not appended, as before. The `snapshotsOfRun` arguments are the same values: `row.Slug == slug` and `row.startedAt == seed.StartedAt`. Correct.
- **`reportcli` calls `ListLanded(sources, slug)`.** With an empty slug the behaviour is the same; with a slug, `runsOfSlug` filters as before. Correct.

**Findings**

1. **LOW — `design`, `internal/reportengine/landed.go:156-183` (`earliestLanding`).** The floor can sit after a commit the exact join maps through the tree-match fallback. Evidence: `landings.go:308-316` maps the oldest chain commit whose tree equals the task commit's tree, with no time bound. The unbounded listing then maps a commit committed before both the task commit and the pair's opening, and the listing of one slug disagrees. This contradicts the doc's "a time before which the landing join maps no commit to run" (`landed.go:156`) and the summary's claim that the listings agree. The unbounded mapping in this case is itself a mis-join, so the impact is limited to the doc claim and the disagreement between listings. Fix: either drop the absolute claim from the doc comment, or note that the tree fallback is bounded by the window.

2. **LOW — `design`, `internal/reportengine/landed.go:157` (`earliestLanding`'s claim about the time join).** The claim "the time join maps a commit committed after the opening of run's pair" holds only when the owner's checkpoint belongs to the current pair. `timeJoinOwners` (`landings.go:415-417`) bounds the checkpoint only by the previous archive tag's time. A pair of the same slug abandoned with no archive tag, followed by a current pair that wrote no checkpoint, opens the window at the old checkpoint, before the floor. The bounded join then skips commits below Since that the full listing could map. It is a narrow case. Fix: take the floor as the older of the opening and the newest checkpoint `timeJoinOwners` would pick for the tag.

No throwaway repository was created.

Tool calls:
1. Grep for `latestBattenHistory`, and a read of `weeks.go` lines 300–379: my context did not show whether the downstream report functions are nil-safe for rows that `joinOnly` leaves unread.
