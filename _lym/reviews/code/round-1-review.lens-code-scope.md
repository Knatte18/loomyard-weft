```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal point or recorded decision that asks for it, and checked that every decision has a change that builds it.

**Per change**
- C1, the cap itself: `brokerLoadedCap` (30 s) at `smoke_broker_test.go:54-57`, the `loadedCapFor` helper at `smoke_broker_hostruns_test.go:169-178`, and its calls at `smoke_broker_gitshim_test.go:39` (writer `darn`) and `smoke_broker_hostruns_test.go:217` (writer `darn` and Master `websterengine.MerriamStrandRole`). This traces to the parent's added decision (writer and Master roles get 30 s in the git-shim and merge tests) and to the Goal's Design point that a slow commit gets a test margin that holds under a loaded tier-2 run.
- C2, the shared role name: the `brokerWriterRole` constant at `smoke_broker_hostruns_test.go:36-37`, which replaces the `"darn"` literal at `smoke_broker_gitshim_test.go:46` and `smoke_broker_hostruns_test.go:228`. C1 forces it: the role passed to `loadedCapFor` has to be the role the strand is added under, so both tests name one constant.
- C3, the wider window: `brokerCallWindow` now derives from `brokerLoadedCap` (45 s becomes 120 s) at `smoke_broker_test.go:58-59`. C1 forces it: a tented call in the git-shim test can chain two brokered operations, each now capped at 30 s, such as a hook's stage followed by the commit, and 45 s no longer covers that. The window is shared, so the broker test's 5 s caller gets the wider window too. That costs time only when a call fails, so it does not slow the broker tests that wait out the cap.

**Per decision**
- Goal, trace slow commit versus stall: no diff change is needed. The trace is the Rationale of the parent's added decision and the commit's `Root-Cause:` trailer, which find the path slow under load, not stalled.
- Goal, fix a stall in the daemon: does not apply, because the trace found no stall. No change is expected and none is made.
- Goal, a margin that holds under load without slowing the cap-waiting broker tests: built by C1, with C3 forced by it. The broker caller keeps `brokerKeepWarmCap` at `smoke_broker_test.go:174`, and `caller` is passed to no `loadedCapFor` call.
- Parent's added decision (30 s for the writer and Master roles in the git-shim and merge tests, broker caller stays at 5 s, no load-reproducing test): built by C1. Its three parts hold: Master's role is the role of `master` at `smoke_broker_hostruns_test.go:391`, the caller role stays at 5 s, and the diff adds no test.

**Findings:** none. Every change traces to a decision or is forced by one that does, and every decision is either built or does not apply.

Tool calls: none; everything needed was already in context. I created no throwaway repositories.
