```yaml
lens: fix-proposal
outcome: reported
```

Changed text that rests on a fact the code or the study does not hold:

1. **MEDIUM.** The F5 text in `_lym/landing/summary.md`, the single-seam bullet: "These four and the two notice tests below are the six."
   - **Summary:** the study does not count the notice tests among its six wiring tests, so this sentence states something the study does not say.
   - **Evidence:** `report.md:386` is the "Wiring: one seam reads config or records from a real hub" row, which says "six of them could be steps over one hub". It names no tests.
   - Notices have their own row at `report.md:391`: "Hub events, notices and mail | 4 tests".
   - The redesign step at `report.md:425` says "the seven that copy a hub for one seam check" and names none either.
   - The proposal assumed the six folded tests match the study's six. The study names none of its tests, so that match cannot be shown. The text should say only that six tests were folded and that the study names neither its six nor its seven.

2. **MEDIUM.** The F2 text in the Design decisions bullet of `_lym/landing/summary.md`: "`TestParentOwnedRefusalNamesTheAdoptOfItsSubject` pins the adopt step that a run owned elsewhere names."
   - **Summary:** that test pins the adopt step for a parent target owned elsewhere, not for a run owned elsewhere.
   - **Evidence:** its rows at `internal/runpusher/parent_decide_test.go:124-125` are `TheLandingTargetAdoptsTheRoot` (`Target{Kind: KindLanding}`, "lym adopt root") and `ABeamPairAdoptsItsSlug` (`Target{Slug: "beam", Pair: true}`).
   - It tests `parentOwnedRefusal` (`parent.go:637`). A run owned elsewhere goes through `ownerBlocker` (`parent.go:648`), which this test does not cover.

3. **LOW.** The F4 change in `internal/loomcli/smoke_helpers_test.go`: `deadline = time.Now().Add(patience)` inside the at-once loop, and the doc line "Each pusher kill restarts the patience."
   - **Summary:** if pushers keep appearing under the root, the patience restarts with every kill and the cleanup never ends. Any non-pusher process left running is then never killed.
   - **Evidence:** a lingering process that starts a fresh pusher more often than every `patience` would cause this. `RecordLanding` calls `RestartPusher`, which shows pushers do get started again (`parent.go:813`).
   - Before the fix the deadline bounded the loop. A narrower fix would renew the deadline only when the kill happens at or past the deadline, which still closes F4's case.

I found no case where the restored F1 steps or the F6 patience change is wrong. The red checks in context show each restored step and the F6 row failing under a break.

I created no throwaway repository.

Tool calls:
- One grep of `report.md` for the notice and wiring rows. My context showed only lines 380–430 of the table, not which row holds the notice tests.
