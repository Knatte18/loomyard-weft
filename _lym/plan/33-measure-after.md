# Card 33 — measure-after

**Edit:**
- `internal/loomcli#builderCallCap`

**Extends:**
- `.scratch/test-cut-loom-plan-ledger.md`

**After:**
- `1-loomcli-rig`
- `9-loomcli-deletion`
- `32-burlerengine-deletion`

**Intent:** Close the cut: measure the six packages after it (D6), recount `builderCallCap` after the run's last parent merge so far (D4), and hand the ledger to the parent so the change description can state it (D5, D6).

Figures after, into the ledger's figures part beside the figures card 1 measured:
run `lym gate test --wait --tier 1 --no-carry ./internal/loomcli ./internal/planparser ./internal/planglyph ./internal/loomrecipe ./internal/loomengine ./internal/burlerengine` in the foreground,
read `lym gate report --slug test-cut-loom-plan` right after, and take each package's `package_costs` entry whose `latest.measured` and `latest.host` match that call.
A package holding `tier1` tests counts only with a non-zero `latest.processes`; when it shows zero, run the same call once more and read the report again, and when it still shows zero, the ledger names the package as unmeasured.
Add each package's test lines and its top-level tests other than `TestMain`, counted as card 1 counted them.
The ledger names every landing merged from the parent branch since card 1's measurement, from `git log --merges` over the task branch, since a landing such as `git-reads-in-process` moves `loomcli`'s `tier1` git calls.

The figures must show, per package, fewer test lines and no more top-level tests than before, and no rise of `loomcli`'s or `planglyph`'s `tier1` git calls (D1, D4).
This card folds no test: a figure that breaks one goes to the parent in the post below, naming the package, the figure before and after, and the landings merged in between, for the parent to rule on.

Then the cap: count the fixture builder call sites `scankit.RequireFixtureBuilderCap` counts in `internal/loomcli` and set `builderCallCap` in `builderbudget_test.go` to that count, so `TestLoomcliTests_StayWithinTheBuilderCallCap` fails on one more.
Card 9 set it after the deletion; this recount takes in every site a parent landing merged since.
When a later parent merge changes the count again, the session that merges it sets the cap to the new count the same way, raising it only by the sites the merge added.

Last, post the ledger to the parent with `lym creel post --parent --expect-reply`, quoting its figures and per-package lists of removed tests,
and ask it to record them with `lym loom decision add`, since the landing's Describe session reads the decision record and never `.scratch`.
The card adds and widens no test; it adds 0 seconds to one `tier0` run.

**ImpactSummary:** One test constant of loomcli changes to the recounted cap; the rest is measurement and a parent post, with no production code or other package touched.
