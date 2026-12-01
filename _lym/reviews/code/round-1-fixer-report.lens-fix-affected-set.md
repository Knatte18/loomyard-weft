```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, rerunning the set-premised findings' searches to check each member is covered.

**Findings left unchecked:** F4 only, whose premise is a single edit rather than a set. F1, F2 and F3 were rerun with one search each. F5 was checked from context.

**LOW — new hand-written answers in `internal/reedengine/serverpanes_test.go` (F2's set, widened by the F5 and F1 fixes)**
- F2's set is "hand-written stand-ins this change adds". `stubListing` is gone, but the change still adds hand-written tmux output through `fake.answer(serverListVerb, …)`.
- The fix itself added the `%10`, `%11` and `garbage` lines, the `$0 100 200` fields on the existing lines, and the answer in `TestListServerPanes_HoldsOnlyTheBindingsTheStatusReadKeeps`.
- `pattern/PATTERN-test-stand-ins.md` says "What it answers is recorded from the real thing, never written by hand … it writes no new content into one" and "No change adds a stand-in this rule forbids".
- The review's F5 fix asked for such lines, and the review did not flag the existing ones. I did not check whether the inventory of standing fakes covers reedengine's fake tmux for new rows.
- In the same class, `runningStrand` in `delivery_test.go` hand-builds a reed record with `PaneID: "%2"` and a `Display`. It is saved through `SaveState`, which extends the older `seedReedStrands` practice.

Everything else is covered:
- **F1:** `Status`'s binding rules are generation clearing, conflicting-binding clearing, `presentPanes` and `engineAliveIDSet`, and the listing now applies all of them. Where `Status` would refuse because the recorded session is still live under another name, the listing reads the strands as not live.
- **F2:** I found no remaining stand-in for a repository module's behaviour in the test lines the branch adds.
- **F3:** the two removed directory-gone rows map to the one listing-step subtest, which keeps the DEBUG count of 0 they asserted. The wire and status steps no longer exist in `Strands`.
- **F5:** the spaced-title, empty-title and unparseable-line cases are all present.

Tool calls (3 of 6):
1. Read `Status` and its pane-listing helpers; my context had only the load path, not `Status` itself.
2. Listed the functions, seams and fake answers the branch adds in test files; my context lacked the combined diff after the fix.
3. Compared removed and added rows and assertions in `delivery_test.go` against main; my context lacked the post-fix comparison.
