---
verdict: APPROVED
prior:
  - id: F7
    status: withdrawn
    answer: "The rebuttal holds. The guard roots `rta.Analyze` at every main and test-support package, and x/tools' rta (go/callgraph/rta/rta.go lines 31-32, 58-59 and 437-438) counts every exported method of a runtime type as reachable, since reflection may call it. `*shuttleengine.Runner` is a runtime type in production, converted to the gatefixer Starter, UsageLimitHolder and WaitReader interfaces among others, so the exported `HasGateWaits` is reached. The pre-existing `HasReplyProbe`, with the same shape and no allowlist entry, passes the same guard. An entry would match no unreachable function and fail `RequireNoStale` (cmd/lym/testonlycode_linux_test.go:103)."
---

No new findings.
This round is incremental and the fixer changed no file, so there is no changed hunk a new finding could sit on.
The focus questions are settled below.
Neither of the two open questions reaches BLOCKING, so neither is raised as a finding.

## Rejected

- Focus 1, `Runner.HasGateWaits` and `PATTERN-test-only-code`: the method complies.
  The guard's analysis counts it as reachable from a main package because it is an exported method of a runtime type, so it needs no allowlist entry.
  An entry would fail the guard.
  Prior finding F7 is withdrawn on that ground.
- Focus 2, a gate call begun before a re-attach and still waiting:
  `reconstruct` (internal/shuttleengine/attach.go:322) sets `createdAt` to the attach time,
  and `waitSpan` (internal/gatecli/detachspans.go:128-130) skips a record whose mtime is not after that time.
  A call that started before the attach wrote its record only at its start, so the record is skipped until the call returns.
  Its return rewrites the record with `End`, which moves the mtime past the window's start.
  From then on the span is read and clipped to the window, so the attach-to-return part is excluded from the deadline after all.
  The time is never lost.
  It is only late, by at most one keep-warm cap after the attach, while the re-attached deadline sits a full run timeout after the attach.
  A timeout can only come from this when the run's timeout is shorter than the call's cap.
  The comment above the stat, "a call that ended before it", is inexact for this case.
  Verdict: not a BLOCKING defect, at most LOW.
- Focus 3, `until` against the text:
  `front.run` (internal/gatecli/detachfront.go:491) records `until` as `f.deadline.Add(f.seams.grace)`, where `defaultGrace` is 120 s.
  `internal/gatecli/doc.go` ("the earlier of now and the call's deadline"), the `CallWaitsIn` doc comment, `TestCallWaitsIn`'s `until` field comment and `_lym/landing/summary.md` all say the call's deadline.
  The call stops waiting at `f.deadline` (`AwaitAnyEvery` gets `time.Until(f.deadline)`), so the grace only lengthens the counted span of a call killed before it wrote `End`, by up to two minutes.
  The text and the code disagree, which is a LOW consistency issue: record `f.deadline`, or say "deadline plus the lease grace".
  It falls under the incremental round's BLOCKING-only rule, so it is not raised.
- Scope note outside the changed hunks: the hub runner in `internal/burlercli/wiring.go:143-153`, which sets a pause geometry and a reply probe, is not wired with `SetGateWaits`, so a burler-launched session still counts its gate waits.
  The change description names this as a bound.
  It predates this round's changes and is not BLOCKING, so it is not raised.

## Focus departures

- "`waitSpan` ... Is a gate call that began before a re-attach and is still waiting left out of the run's deadline as the answer key requires?"
  and "`front.run` ... records a wait's `until` as the call's deadline plus the grace ... Does the text match the code?"
  Both are settled above under `## Rejected`, not raised as findings.
  The incremental round's rule allows a new finding only at BLOCKING and only on a changed hunk.
  This round's changes file lists no file, and neither verdict is BLOCKING.
