```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge each review proposal the fixer carried out as proposed (fix-proposal lens).

**[MEDIUM] F4: the relay can't see a reply through `Log` filtered by the original's id** (card 9, the relay paragraph: "Before `Reply`, it reads `Log` filtered by the original's id … When the log shows the original settled unanswered, replied to or ended unread")
- `Store.Log` keeps an event only when `entry.ID == filter.ID` or `slices.Contains(entry.Unread, filter.ID)` (`internal/creelengine/verbs.go:1164`).
- A reply is journaled as `eventPosted` under its own id. The original's id sits only in `LogEntry.ReplyTo` (`fold.go:289-290`), which the filter never matches.
- The case: the asker's question was already answered by another reply. The relay reads `Log{ID: original}`, finds no reply, and still answers. That is the double answer F4 meant to stop.
- The journal also has no "replied" or "ended unread" event (`journal.go:22-67`, `chase.go:29-33`), so two of the three states the card names have no event to read.
- The step can't be carried out as written. It needs a filter that matches `ReplyTo`, a read of the reply's posted entry by its receiver, or the exact events named, such as `unanswered`, `expired` or `aged`.

**[MEDIUM] F7: `dobbyengine/doc.go` keeps saying the dobby's lines go to the orch** (card 10: "`dobbyengine/doc.go`'s passages on `Deps.Notice`, `Triage.Post` and the knock-off's `Orch` say the same")
- The package doc defines "The nearest live orch" as "where the hub wiring sends the dobby's lines" (`internal/dobbyengine/doc.go:8-10`).
- Thirteen lines in that doc say a line goes "to the nearest live orch" or "to the orch". Examples: the repeated-failure notice (`:93`), the tidy report (`:529`), the line at `:566` and the `[dobby intake]` line (`:640`).
- Once card 10 lands, all of these lines go through the module first. The proposal rewrites three passages, so the header definition and the other passages still describe a destination the wiring no longer uses.
- The card should rewrite the header definition, which covers every passage that uses the term, or name every passage that states the destination.

The other proposals hold:
- F2: `KindNotice`, no row, information.
- F3: no error result plus the row for a parent with no directory. `ParentOf` reads the origin record without looking at the parent's directory (`hubgeom/parentof.go:42-75`), so `DobbyGeometry` is the read that fails, and the rule answers the orch.
- F5, F6, F8, F9, F10, F11.
- The moves in F1: no test reads `verbs.go`, `fold.go` or `dobbydeps.go` by file name, except the ratchet guard itself.

No throwaway repository was created.

Tool calls:
1. Searched the tests for any that read `verbs.go`, `fold.go` or `dobbydeps.go` by name, and listed creel's journal event names. My context had neither.
2. Read `dobbyengine/doc.go`'s header and its count of orch-destination lines, and `hubgeom.ParentOf`'s body. My context had only grep fragments of each.
3. Read `Store.Log`'s filter and `LogEntry.ReplyTo`, to check whether a reply can be found by the original's id.
