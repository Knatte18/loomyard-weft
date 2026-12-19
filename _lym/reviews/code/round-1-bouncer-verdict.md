---
verdict: CONTINUE
rationale: "Round 1 carries 2 BLOCKING findings (F1, F2) and 2 MEDIUM design findings (F3, F4), so the loop has not converged; no finding is relabelled."
---

The decision rule asks for `CONTINUE` on either count:

- **BLOCKING:** F1, the Done-when bar of at most 4,209 tier1 git calls for `internal/fabricengine` is not met (5,422 measured); F2, repeated literals where a named constant exists (PATTERN-code-conventions).
- **Gating-class at MEDIUM or worse:** F3, `readsInProcess` admits repositories and environments where the in-process read differs from git; F4, `refAt` reads every git error as an absent ref.

No finding is relabelled or departed. No conflict between a `PATTERN.md` entry and this judge's instructions came up.

F1 is class `decision`: the review says only the run's parent can accept the shortfall. The alternative it names is to keep the bar, move the remaining reads and cut fixture-setup git, then measure again.

Focus departures. The review records one directive as partly unsettled:

- `core.precomposeunicode` not driven against real git: **ratified**. The run is on Linux, where precomposition does not apply.
- `core.ignorecase` not driven against real git: **rejected**. The setting can be set in a repository on Linux, so it goes into the round 2 focus.
