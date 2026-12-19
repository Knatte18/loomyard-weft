```yaml
lens: fix-way-forward
outcome: reported
```

Task: check that each way forward the fix introduced can be reached and makes progress (fix-way-forward lens).

**1. MEDIUM.** The local-landing flow may not reach the steps D6 says it covers.
- **Changed text:** D6's `landingshed` bullet, from "Each other seam the local landing calls is filled by the exported reader that `loomcli`'s `landingDeps` calls for it" through "ends the flow short of the step that calls it, and that step's existing test stays."
- **Problem:** the bullet gives two fallbacks for a seam that `loomcli` fills only through an unexported helper, and they conflict. One says leave the seam nil and take its nil case. The other says end the flow short of the step. The plan writer has no rule for which one applies, and either choice can keep the flow from covering what D6 promises.
- **Evidence:**
  - `internal/landingshed/finalize.go:1014` has `handOff := decideHandOff(fz.deps.PushSkipped, fz.deps.LandLocally != nil)`, and `:1028` calls `fz.deps.LandLocally(landed)`.
  - In production, `LandLocally` is filled only by `loomcli`'s unexported `landLocally` (`internal/loomcli/landingdeps.go:928`).
  - The same holds for `ParentOwner` (`landingdeps.go:814`) and `HandOver` (`landingdeps.go:866`), both nil-checked at `finalize_owner.go:83`, `:92` and `:135`.
- **Effect:** with `LandLocally` nil, the flow takes a different hand-off branch than a production local landing. With the "ends short" rule, the guarded fast-forward and ledger landing it is meant to cover may sit behind the seam it stops at. Either way the flow named "a local landing alone (… guarded fast-forward, ledger landing)" may never reach those steps, and the plan writer is left with the deferred research that F1 objected to.

**2. LOW.** The rerun rule in D8 has no exit when the failure is deterministic.
- **Changed text:** D8, "so a before call whose package fails runs again before its figure is read".
- **Problem:** before calls run on untouched code, before any card edits a test of the package. A package that fails deterministically there fails again on every rerun, so no figure is ever read.
- **Evidence:** `internal/gatecli/ratchet.go:229` records a cost only when `measured.measured &amp;&amp; !measured.failed &amp;&amp; measured.costed`. D8 says no figure exists without a pass but names nothing to do when the rerun fails again, such as stating the figure as missing in the change description.

I created no throwaway repositories.

Tool call:
- One grep of `parentlock.Owner`'s fields, of the `fz.deps` calls of `LandLocally`, `ParentOwner`, `HandOver`, `OwnedElsewhere`, `ParentHoldsTaskWork` and `AdoptSubject` in `landingshed`, and of where `loomcli` defines `landLocally`, `parentOwner` and `runHandOver`. My context held only the list of seams `loomcli` fills, not which of them the local path calls or whether they are exported.
