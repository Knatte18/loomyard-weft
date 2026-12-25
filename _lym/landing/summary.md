# Merge the parent in Weaver's batch gate; name a verify's failing step

Weaver's batch attempts no longer stop for a hand-made parent merge when their branch only lacks a cost baseline's landing.
A plan-level verify that names no failing test now says in its stop reason what failed.

**Batch gate**

- When a run's only failures are budget findings, some judged against cost baselines the branch lacks,
  the gate merges the parent branch once and runs again on the merged tree, as the plan-level verify already did.
- A merge that conflicts, is refused or leaves the tree unchanged ends the attempt, with the reason in its findings.
- If the attempt already reported `NEEDS_PARENT` or `FAILED` and the merged tree passes,
  the session is asked once to rewrite its report.
  A report left unchanged still decides how the attempt ends.
- The batch prompt tells the session neither to make that merge nor to hand it over.

**Plan-level verify**

- With no failing test in the log, the stop reason names the failed runs, such as a vet, lint or build step,
  with the start of their findings, or the end of the log when the log names no run.
  The fixer's findings and the failure record name the step too.
- No fixer starts when the rerun was refused before any run failed, when its shell could not start,
  or when every failed run hit a resource shortage.
  The row stops and names that cause.

Closes #545
Closes #543

**Design decisions**

- A call that could not derive its scope still goes to a fixer, since the tree's own code can cause that.
  So does a NuGet restore failure, since a wrong package reference can cause it.
- The rule that tells a refused call from a failed run moved from `landingshed` to `verifytree.FindEndedCall`,
  and both callers use it.
  Landing behaves as before.
- The new cases are rows and steps of `TestRun` and `TestRunVerify_MergesTheParentForItsCostBaselines`.
  No test covers a batch gate that merges under an `OK` report:
  a break there costs one extra prompt, and each merge over a real pair starts many git processes.

**To check by hand**

- The new wording in `weaver-template-batch.md` has not been tried with a live batch session.

## Merge danger

**Door:** two-way
**Blast radius:** weaver
