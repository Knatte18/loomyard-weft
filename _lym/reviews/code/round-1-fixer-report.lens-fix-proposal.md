```yaml
lens: fix-proposal
outcome: reported
```

Findings: 1 (LOW). No finding on the proposal itself.

**Cases tried against the F1 change (clear the commit-side `Parked` unless the parent held a park on that slug):**
- A part filed by the commit under a project the parent already had parked is still counted as parked. `Parks.Of` walks the project chain, and the project's own parent `Parked` is kept. The row `ADraftPartTheCommitFiledUnderAParkOriginLiftedIsReleased` pins this.
- A park the commit adds and that lands is not a lift either way, so clearing it changes nothing.
- A park the commit adds on a new project that the parent lacked is now ignored. That is the intended behaviour: a lift needs origin's side to have held the park, and origin's pass covers it.
- A commit that removes the park the parent held is unaffected. It stays absent from both lists, and origin's pass handles the lift.

I built no case where the proposed change is wrong.

**[LOW] `doc.go` is stale against the fix**
- Changed text: `internal/boardengine/doc.go:321`, "It judges the part parked when origin's entries or the commit's put it under a park,".
- The fix narrows the commit's side to parks the commit's parent held. The sentence still says the commit's entries put the part under a park, with no such limit. The `Apply` doc comment in `replay.go` and the `releaseReplayedRaddleParts` doc comment were updated, so `doc.go` now disagrees with them.
- Suggested edit: add "a park the commit adds counts only when its parent held it" after line 321.

Calls made:
1. `grep -n -i "park" internal/boardengine/doc.go`: to see whether `doc.go` describes the commit-side park judgement. The fixer's context did not show that file after the fix.
2. `Read` of `doc.go` lines 319–324: to get the exact wording of the stale sentence.

I created no throwaway repositories.
