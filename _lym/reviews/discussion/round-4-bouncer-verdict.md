---
verdict: CONTINUE
rationale: "Round 4 carries four BLOCKING findings (F49, F50, F51, F52), while five of the six keys open after round 3 are resolved (F43, F44, F45, F47, F48), so the loop is progressing and is not circling"
---

The latest round carries BLOCKING findings, so the loop has not converged.

- F49 (the read-only remount pass fails on mounts hidden under the fresh `/proc`) is a new key, class `design`.
- F50 (a run can lower `RLIMIT_CORE` and switch piped core dumps back on) is a new key, class `design`.
  It concerns the same Bound as the isolation key behind F43, but the reviewer resolved F43 and filed core dumps separately, so it gets its own key.
- F51 (the declared `PATTERN-gate-farm` text is narrower than what the record sends) reopens `gate-farm-pattern-text-narrower-than-decisions`, last open in round 1.
  It cites a declared PATTERN entry, so it stays BLOCKING.
  Its class stays `consistency` as filed; the verdict does not turn on it.
- F52 (carries F46) keeps `stand-ins-lack-recording-and-contract-test` open.

F51 and F52 are BLOCKING findings on keys open in an earlier round.
This is not `CIRCLING`, because the round made progress:
the other earlier keys closed, the reviewer accepted part of the stand-in fix, and F51 comes with replacement text.

The review has no `## Focus departures` section, so there is nothing to ratify.
No finding was relabelled.
No finding is class `decision`.
F52's fix says the parent must ask the operator for some recordings before the implementation run;
that is part of a `design` finding and goes to the fixer as filed.
