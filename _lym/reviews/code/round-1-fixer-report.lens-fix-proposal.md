```yaml
lens: fix-proposal
outcome: reported
```

Findings on the fix-proposal lens:

1. **LOW (consistency)** — `_lym/landing/summary.md`, Design decisions: "An assertion was dropped from tier2 only where an existing or new tier0 row pins the same decision."
   - F8 was fixed by keeping only the helper-level test and adding a comment that the `AddStrandUnless` wiring is unpinned (`strandplan_test.go` doc comment).
   - The deleted tier2 `TestAddStrand_LogsAttributionOnlyOnColdBoot` assertion therefore has no tier0 pin, which contradicts that sentence.
   - F7's proposal, "keep the sentence once F3 is fixed", does not hold once F8 stays partial. The summary needs one sentence naming this gap.

2. **LOW (consistency)** — `_lym/landing/summary.md`, Measurements: the reedcli tier2 "after" figures (21.8 s and 21.1 s) predate three changes.
   - F5 restored the teardown cycles from 2 to 3 and the stability window from 500 ms to 2 s.
   - F3 restored several tier2 assertions.
   - F6 reordered the watchdog boot.
   - The figures and the "earlier 7.4 s" line no longer describe the committed tests. F4 (the parent's ruling on the 15 s target) rests on these figures, so the parent should know the numbers are stale.

3. **LOW (proposal cost)** — `smoke_teardown_test.go`, F5: restoring `cycle < 3` and the 2 s window is the review's proposal, and it adds time to the suite the board entry wants shorter.
   - It is sound only because the other option, a `Loosened-Check` trailer, needs a measured cause that nobody has.
   - It still counts against the F4 figure, so it should be recorded there.

Checked and found no breakage:
- **F1:** the helpers the new `!windows` file calls sit in files with no OS constraint.
- **F2:** the Windows branch drops only `@lym_unseen=1`, matching `markOwnWindowLocked`, which skips unseen only when `runtime.GOOS == "windows"`.
- **F10, mark rows:** the folded rows keep the overview-with-unseen case through the "untitled overview, follow on" row.
- **F10, join merge:** the `no pane` row sends no split, and the refusal row sends one.
- **F10, Down fold:** the corrupt-state `SiblingLive` row asserts the kill-session sequence, the exact-name argv and the deleted state file.
- **F13:** the header claim holds. `TestDown_EndsTheServerOnlyWhenNoSessionRemainsAndWritesTheStop` (`lifecycle_integration_test.go:179`) proves the end-of-server and discover-stop behaviour.
- **F12:** both sandbox lines now name a subtest that exists.

Tool calls:
1. `grep` on `internal/reedengine/lifecycle_integration_test.go`, to confirm the F13 header claim; my context lacked that file's test list.

No throwaway repositories created.
