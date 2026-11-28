---
round: 1
focus:
  - "internal/gatecli/green.go `subtract` and `reportCarried`: does every tier or invocation skipped on an earlier pass name that pass in `reused_from` and on stderr? Trace package entries under the go scoper, both where they empty the invocation and where they only narrow it, and tiers with several invocations or modules."
  - "internal/gatecli/green.go `recordPass` and `recordInertCarried`: does the `Run` an entry stores name the run or runs that passed its coverage, including a whole entry assembled from carried packages plus a passed remainder, multiple invocations, entry merging in `with`, and a run whose log path is empty or unwritten?"
  - "internal/gatecli/run.go `runTest`: `openGreen` reads tree and cleanliness from `request.root` before `checkoutRoot` replaces it. For the landing batch gate and any other checkout-root call, is the tree a pass is keyed on the tree the tests ran on, and does it reuse only an exact match?"
  - "The reuse key against the amended entry: do `tierFingerprint`, the dirty-worktree check and the record key cover the tier, resolved target set, command, env from the gate config, changed gate config, and untracked files a test could read (ignored ones included)? Does the inert-history carry stay within what the entry allows for Finalize's post-merge gate and the batch gate?"
  - "Exclusions and opt-out: is there any path that skips tier3, a manual tier or an opted-out key's tier without going through `greenRun.reuses`, including guard, vet and build steps, manual-flag calls with an empty gate key, and failed or abandoned runs? Is `reuse` handled wherever gate config keys are decoded, validated, merged or documented?"
  - "`lym gate report`: does it count reused tiers apart as the entry asks, for fully and partly reused tiers? Check the claim in the change description about the `carried` column against the report code."
  - "_lym/landing/summary.md: check its claims about behaviour that predates the diff, and its `## Merge danger` call, against the new `green.json` and run-record fields and the new `gate.gates.<key>.reuse` config key, including what an older binary does on reading each."
---

The diff extends an existing green record, so much of what the entry asks for rests on code the diff does not touch.
Those parts need checking in the current source, not taken from the change description.
