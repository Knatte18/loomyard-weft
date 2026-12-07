---
verdict: CONVERGED
rationale: "Round 3 raises no findings and withdraws F7 (has-gate-waits-test-only-unlisted), showing that rta counts the exported HasGateWaits on the runtime type *shuttleengine.Runner as reachable and that an allowlist entry would fail RequireNoStale; no BLOCKING finding and no gating finding on an earlier-open key remains. Both focus departures are ratified."
---

Round 3 carries no findings.
The one key open from round 2, `has-gate-waits-test-only-unlisted` (F7), is withdrawn on concrete evidence.
The test-only-code guard's rta analysis counts every exported method of a runtime type as reachable.
`*shuttleengine.Runner` is such a type in production, and the pre-existing `HasReplyProbe` passes the guard in the same shape.
An allowlist entry would match no unreachable function and fail `RequireNoStale`.
The key is resolved.

The review's `## Focus departures` section is ratified.
It settles the re-attach question and the `until`-versus-deadline wording under `## Rejected` instead of raising them.
The incremental round allows a new finding only at BLOCKING on a changed hunk, the fixer changed no file, and the review judges both at most LOW.
The re-attach case loses no time; it only counts it late, by at most one keep-warm cap.
The wording gap concerns the lease grace of up to two minutes.
Neither reaches BLOCKING, and neither is a `design` finding at MEDIUM or worse.
The note on the burler hub runner not wired with `SetGateWaits` is a bound the change description names.

No finding was relabelled.
