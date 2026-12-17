```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set against its siblings, docs, tests and each finding's set.

**Unchecked sets:** none among F1–F6, F8 and F9. F7 is a single line with no set.

**Findings**

1. **LOW**: `deliberate_stop` has no entry in `contracts/specs/loom-status-spec.md`.
   - Changed text: the drivers and both driver stencils now act on `loop.deliberate_stop` (`internal/sheddriver/driverules.go`, `shed-template-driver.md`, `shed-template-driver-guide.md`).
   - Evidence: the spec has a section each for the sibling loop-envelope flags, `## The hand_back key` and `## The restep_hold key`, covering what sets the flag and what a driver does with it. It has nothing on `deliberate_stop`.

2. **LOW**: a teardown stop now gets a way forward that cannot be carried out.
   - Changed text: `deadLoopStop` sets `DeliberateStopCause` for the teardown's mark, so `interruptedError` says "re-run lym shed step <run> --until-stop only when the run is meant to go on".
   - Evidence: the same stop's detail says "no loop runs again until the pair is removed", and `internal/shedverbs/doc.go` says the mark stops every invocation. A re-run never steps the run. The old generic way forward also said to re-run, so the flaw is older than this fix, but the new wording restates it for teardown.

I created no throwaway repositories.

**Tool calls**
- grep for `restep_hold`/`hand_back` outside the changed files: my context lacked the specs and role docs that carry the sibling keys.
- grep for teardown-mark, notice and `interrupted-stop` mentions outside `shedverbs` and `runproc`: my context lacked other packages' docs.
- grep for consumers of the failure tally, plus `deliberate` mentions: my context lacked the other `reportengine` files (F6).
- grep for other readers of the loop stop envelope: my context lacked any reader outside `sheddriver` (F2).
- read of `loom-status-spec.md` key sections, a grep of `pairteardown/doc.go` and the branch diffstat: my context lacked the spec text.
- grep of tests for the old stop forms: the gate ran only the changed packages and guards, and my context lacked other tests' assertions (F3, F9).
