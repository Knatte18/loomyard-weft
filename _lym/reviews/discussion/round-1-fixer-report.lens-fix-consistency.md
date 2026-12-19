```yaml
lens: fix-consistency
outcome: reported
```

fix-consistency: checks that the changed text agrees with its sibling decisions, criteria and cross-references.

**MEDIUM: one D9 guarantee does not hold for one of the three steps it covers.**
- Changed text, in D9: "A step that releases the lock or rewrites the record does so after a hold …" and "Such a step sets the fresh-start wait below its hold, so a start misread as fresh refuses and the step fails."
- The second sentence covers all three kept steps, but it only works for the steps that expect the lock to be taken (the re-exec release step and the no-ticks step).
- The rewrite step (`loop_test.go:439-460`) expects a refusal (`ErrDobbyRunning`) and no notice.
- If that start were misread as fresh, it would also refuse, and a fresh start never posts a notice (`loop.go:408-410` posts only when `reexec`). So that step passes, not fails.
- The guarantee therefore contradicts the step it governs. Either scope the sentence to the steps that take the lock, or give the rewrite step a check that tells a re-exec from a fresh start.

**LOW: the support log's Turn 1 read list is now out of step with the reasons that rely on it.**
- Changed text, in `support-log.md`: the Rejected alternatives cap bullet and Q5 now rest on the `test-cut` project's `test-growth-guard` entry.
- Turn 1's read list (`support-log.md:9`, "Read the board entry, the `test-cut` project, the touching entries (...)") still does not name that entry.
- The review's Issue for F6 pointed this out ("the support log's Turn 1 read list leaves it out"), and the twin was left as it was.

Other changes checked, no conflict found:
- D1's ground sentence, checked against D3's rationale.
- D1's new battencli candidates, checked against D3's "pure table tests and the D7 guards".
- D2's rig wording, checked against the D2 criterion.
- D5's criterion, checked against D10's count definition.
- D9's criterion, checked against the D9 text (the 500 ms bound fits "a few hundred") and against Scope Out for `internal/beamcli`.
- The F8 evidence sentence.
- The Open risks twin of F6.
- The support log's real-lock bullet, checked against D9's rationale.
- The removal of "injected clock": no stale twin left.

Tool calls:
- One grep of `decision-record.md` and `support-log.md` for stale twins of changed phrases (injected clock, old D9 title, sleep seconds, cost baseline, hub copies). My context held those files only from before parts of the edit and did not show these other lines.

I created no throwaway repositories.
