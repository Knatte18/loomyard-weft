```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check that the code this fix changed is correct, run through concrete inputs.

No findings.

- **`countLandings` (F3):**
  - Unreadable driven beams, new landings `m1` and `r1`: `drivenDescribed` returns `nil, false` and the callback returns nil. Neither slug goes into `CountedLandings`, so nothing is described and no agent starts.
  - Next tick, beams readable: both slugs count again, and `r1` goes to `DrivenDescribes["r"].Landed`.
  - A dobby with no driven-beam seams: `drivenDescribed` returns `nil, true`, so behaviour is as before.
  - Before the early return, the callback still writes the machine-landing marks and clears `LandedSinceTidy` once. Both were written before the fix too, and the next tick does not undo either.
  - With the driven beams unreadable, `describeStep` finds `DrivenDescribes` empty and returns early, so the harness's `step` does not stop the test. The parent's red-check showed the new assertion path fails with the defect in place (`describe_test.go:633`).
- **`owedLine` (F2):**
  - Board entry, no attempt, `BoardSync` set: the line names the way forward.
  - `BoardSync` empty: it falls through to the plain no-pusher line, with no panic and no empty `(way forward: )`.
  - The only production caller filling `PushSummaryDeps`, `hubPushSummary`, sets `BoardSync`, and the test harness sets the literal the existing assertion expects.
  - `fabriccore` and `fabriclayout` no longer appear in dobbyengine production code. The allowlist no-stale check passed in the gate (`reportflush_test.go` imports them, but only as a test file).
- **Doc-only changes (F4, F5, F6, F1):** no code paths.

No further tool calls made. No throwaway repository created.
