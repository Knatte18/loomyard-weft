```yaml
lens: code-correctness
outcome: reported
```

Restating the task: run each function and branch the diff adds or changes on a concrete input, and report what is wrong (code-correctness lens).

**List: function or branch, the case I ran, correct or not**

*hubevents*
- `Recorder.Append`, empty drafts: returns at once. Correct.
- `appendLocking`, Bolt dir missing: the Stat error is logged and nothing is written. Correct.
- `appendLocking`, lock still held after the wait: "still held" is logged, nothing is written, and the lock is released by defer. Correct.
- `AppendHeld`, run inside the write section: takes no lock, so it never waits on the section's own hold. Correct.
- `write`, absent file: `readLines` returns nil, `appendToFile` makes the dir and the file. Correct.
- `write`, file with no final newline: one newline is added before the new lines. Correct.
- `write`, `newID` fails: returns before anything is written. Correct.
- `write`, a draft batch of 3 replay losses: all 3 lines get the same `stamped` time with random ids. `sortLines` (ReadSpan, replay) then orders them by random id, so the lost-then-refused replay order the batch was built in is lost. **Finding 3.**
- `prune`, `RetentionDays` 0 and no `_lym` under the Bolt dir: `LoadOrTemplate` falls back to the template, 14 days. Correct.
- `prune`, an invalid `report.yaml`: logged, nothing dropped, the append goes on. Correct.
- `prune`, a line 14 d 1 h old: kept. A line 16 d old: every line older than 14 d goes, the 14 d 1 h one too. Matches D8. Correct.
- `commit`, `SkipGit`: no commit and no pusher. Correct.
- `commit`, `CommitPathsHeld` fails: logged and the pusher still starts; the line stays dirty for `commitDirty`. Correct.
- `CommitPathsHeld`, file on disk: judged Stage and committed with a pathspec (`git commit -- files`), so other dirty board files stay out. Correct.
- `CommitPathsHeld`, an empty stage: commits nothing. Correct.
- `Event.MarshalJSON`, nil Unknown: returns the known keys. With Unknown: the closing brace is cut off and the keys are added in sorted order. Correct.
- `Event.UnmarshalJSON`, a line with an extra key: kept in Unknown. Correct.
- `parseLines`, blank lines: skipped. Undecodable line: kept with `decoded=false`. Correct.
- `ReadSpan`, absent file: empty Span. Zero `since`: every line, with Start the earliest decoded line. Correct.
- `Replayer.Apply`, the test's chain: origin plus added lines, less pruned lines, in time then id order. A second apply is Empty. Correct.
- `Replayer.Apply`, origin has no record: the commit's added lines are written. Correct.
- `Replayer.Apply`, commit deletes the record (After nil): every parent id is dropped from origin. Correct for a whole-file prune.
- `Replayer.Apply`, a local commit adds an undecodable line: the line is dropped silently and no Refused finding is reported. **Finding 5.**

*fabricengine*
- `Mutations.TakeReplayLosses`, nil receiver: returns nil. Two takes: the second returns nil. Losses added after a take: only the new ones come back. Correct.
- `recordReplayLosses`, nil receiver: no-op. Correct.
- `Bolt.Push`, SkipGit: PushRecorded returns nil and no losses come back. Correct.
- `Bolt.Push`, a retry that replays twice: both replays' losses are accumulated in the rec and returned beside the error. Correct.
- `reportReplay` call sites: they run only when the replay returned no error. A replay that failed and restored its start tip records no loss, which is correct since nothing was lost.

*boardengine*
- `boardCriticalSectionRollingBack`, afterSave or render fails: returns before the event is appended, so a rolled-back write has no event. Correct.
- `boardCriticalSectionRollingBack`, a noWrite result: returns before the append. Correct.
- `boardWriteDraft`, rename: `loaded` was renamed in place, so the old slug is neither "removed" nor "created". The event reads "renamed a to b". Correct.
- `boardWriteDraft`, merge: lists each removed entry and the upserted one. Correct.
- `boardWriteDraft`, queue move: `Released` stamps change, so the event reads "changed …: released". Correct.
- `boardWriteDraft`, intake import into an existing entry: "folded". Into a new entry: "imported". Correct.
- `boardWriteDraft`, `upsert --record-file` with the entry body unchanged: `RecordBodySHA256` is unchanged, `revised` is left out, and no other field differs. It reports false, so the decision-record replacement, a committed write-section write, records no event. **Finding 1.**
- `changedTaskFields`, a key absent before and set after: reads "none → value". A string of "": reads "none". Correct.
- `SetRunStatus`: the copy has `noEvent` set. Correct.
- `AppendReplayLosses`, no losses: returns. Board fails to load: the event names no entry. Correct.
- `AppendReplayLosses`, a finding from another replayer whose Entry equals a board slug: it gets that board entry's handle, and the text never names the replayer. **Finding 2.**
- `pushOwnerCommit`, push error: losses are appended before the classified error returns. Correct.
- `pushOwnerCommit`, clean push with losses: HasUnpushed reads false before the event commit, then returns nil. Correct.
- `pushOwnerCommit`, deferred then attempt 2: the event commit rides in attempt 2's push. Correct.
- `syncBoard`, losses and a push error: appended, then the error returns. Correct.
- `syncBoard`, losses and success: reports progress and the next pass pushes the event commit. That pass's push replays only the event commit, which `hubevents` never loses, so the loop ends. Correct.
- `syncBoard`, losses and a failed append: one extra pass with nothing to push, then it ends. Correct.
- `writePushed`, `SetOwners` (pull), `commitBoardWriteAndPush`, `PullBolt`: each appends after `PullThenCommitWritten` has released its lock, so the lock is free. Correct.

*boardcli*
- `takeWhy`, nil map (bare-handle payload): reads absent, and delete on a nil map is a no-op. Correct.
- `takeWhy`, `"why":3`: refused. `"why":null`: also refused, since null is not a string. Acceptable.
- `intakeClose`, CommentAndClose fails: returns before the event. Success: `RecordIntakeClose` appends with the bounded wait. Correct.

*battencli and beamcli*
- `pullBoltForCatchUp`, `pullBolt`: losses are appended before the error check. `dobbyActor` returns "" when the shortname does not read or does not format, which falls back to the session's actor. Correct.

**Findings**

1. MEDIUM, design, `internal/boardengine/events.go:238` (`boardWriteDraft`). An `upsert --record-file` that replaces the stored decision record but leaves the entry body alone records no event. The draft diffs entries only: `recordupsert.go:66` writes the record and `recordupsert.go:71` sets `RecordBodySHA256` from the unchanged body, while `revised` is in `eventUnstampedKeys` (events.go:136). That misses D9's "one event per committed board write in the write section". Evidence: `events.go:272-274`, `recordupsert.go:54-75`.
2. LOW, design, `internal/boardengine/events.go:190` (`AppendReplayLosses`). A replay finding is named as a board entry whenever its Entry string equals a board slug, whichever replayer reported it. `ReplayLoss` carries no replayer name (`mutation.go:248-251`), and `ReplayVerdict` merges every replayer's Lost and Refused (fabriccore `replay.go` 505-510). So a heddle replayer's loss can be filed under an unrelated board handle, and `replayLossText` never says which record lost the change.
3. LOW, design, `internal/hubevents/record.go:655-668` (`Recorder.write`). Every draft in one append gets the same `stamped` time and a random id. `sortLines` (`event.go:253-270`, used by ReadSpan and `Replayer.Apply`) therefore puts the lines of a multi-loss append in random-id order, not the replay order `AppendReplayLosses` built them in.
4. NIT, design, `internal/hubevents/record.go:741-753` (`commit`). A failed `CommitPathsHeld` leaves the record dirty. Until a sync commits it, any pull whose replay meets origin's change to the record skips as dirty (`fabriccore/boltpull.go:142-150`). The pusher started on that path heals it, so it is transient only.
5. NIT, design, `internal/hubevents/replayer.go:840-845`. A local commit's undecodable line is dropped from the merge without a Refused finding, so it vanishes with no trace. That loses no data in practice, because this binary only writes lines that decode.

Tool calls:
1. grep of `fabriccore/boltpull.go` for the dirty-skip rule and of the fabricengine exclude seeding: my context lacked whether a dirty record makes a pull skip.
2. Read of the Board struct and `stampReleases`: my context lacked whether `WithWhy`'s copy is safe and whether a queue or status write stamps `released`.

I created no throwaway repositories.
