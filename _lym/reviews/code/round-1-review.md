---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/creelcli/smoke_broker_test.go:51
    summary: The brokerKeepWarmCap doc comment still calls it the keep-warm cap of every tented call, but the writer and Master roles of the git-shim and merge tests now take brokerLoadedCap.
    fix: "In internal/creelcli/smoke_broker_test.go, replace the line `// brokerKeepWarmCap is the keep-warm cap of every tented call.` with `// brokerKeepWarmCap is the default keep-warm cap of a tented call, short so a test that waits out the cap stays fast.` and keep the stamp line below it unchanged."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/creelcli/smoke_broker_test.go:59
    summary: The call-window Loosened-Check trailer of 2a354a808 names only the broker test, whose caller keeps the 5 s cap, and gives no measured or derived cause, while the window's widening to 120 s in the git-shim and merge tests, the two tests that need it, is named by no trailer.
    fix: "Make a new commit (never amend) whose message carries a Loosened-Check trailer naming TestSmokeTentedGitReachesTheHostThroughTheShim and TestSmokeTentedMergeTaskRunsItsStepsOnTheHost for brokerCallWindow, 45 s to 120 s, with the derivation from the branch's own figures as its cause: a pre-commit hook's brokered stage and the commit, each up to brokerLoadedCap (30 s), plus the tent's start, can pass 45 s. In the same trailer, or a second one naming TestSmokeTentedCallerReachesReedOnlyThroughTheBroker, state that its caller keeps the 5 s cap and the wider window costs it time only when a call fails. Unverified: whether an empty commit carrying only trailers passes this repository's commit checks; if it does not, attach the trailers to the commit that fixes F1."
---

### [MEDIUM] `brokerKeepWarmCap`'s comment says it covers every tented call

**Location:** internal/creelcli/smoke_broker_test.go:51

**Issue:** The comment opens `brokerKeepWarmCap is the keep-warm cap of every tented call.`
After the diff, `loadedCapFor` (smoke_broker_hostruns_test.go:169-178) gives `darn` in the git-shim test, and both `darn` and `webster` in the merge test, the 30 s `brokerLoadedCap` through `claude.keep_warm_cap_roles`.
The comment no longer describes the code, and the new `brokerLoadedCap` comment directly below it contradicts it.

### [MEDIUM] Call-window trailer names the wrong test and gives no measured cause

**Location:** internal/creelcli/smoke_broker_test.go:59

**Issue:** `brokerCallWindow` is read only by `tentedCall.wait` (smoke_broker_test.go:399-404), so all three broker smoke tests share it.
Commit 2a354a808's third `Loosened-Check:` trailer names only `TestSmokeTentedCallerReachesReedOnlyThroughTheBroker`, whose caller keeps the 5 s cap and does not need the wider window.
Its cause, that no call reached the old window, is not a measurement.
The widening matters in the git-shim and merge tests, where a hook's stage and the commit can each take up to 30 s, but no trailer names those tests.
The rubric requires a trailer that names each loosened limit and a measured cause.
The first two trailers match the diff: 201 ms matches internal/gitshim/doc.go:24, and 45 s to 120 s is 3·5+30 to 3·30+30.

## Focus verdicts

- Wider cap coverage in the git-shim and merge tests: every strand whose brokered or gated call must end on the host's answer gets 30 s.
  These are `darn` in both tests and `webster` (Master) in the merge test.
  The roles resolve through `LYM_STRAND_NAME`, which the pane exports (reedengine/panebin.go:48), and the `startTented` env prefix keeps it.
  The `code-fix` strands `other` and `bystander` run with `LYM_STRAND_NAME=` cleared.
  Their calls take the `DefaultAwaitCap` fallback (250 s) whether or not the diff applies, and the broker refuses them on identity without waiting out a cap.
  They need no wider cap, so this is not a defect.
  The daemon-socket waits and joins named in the record's Seen section all belong to `darn`, now at 30 s.
- No subtest in either test relies on reaching a cap, so none changes meaning or runs longer under 30 s.
- Other broker smoke tests: `TestSmokeTentedCallerReachesReedOnlyThroughTheBroker` still makes host calls under its caller's 5 s cap, among them reed list, status and remove, replay, and post --parent.
  The parent's added decision keeps the broker caller at 5 s, so the record settles this and it is no finding.
- Comments: `brokerKeepWarmCap` is stale (F1).
  The comments on `brokerLoadedCap`, `brokerCallWindow`, `loadedCapFor` and `brokerWriterRole` describe the code.
- `brokerCallWindow` derived from `brokerLoadedCap`: the window bounds only a failed call, since `awaitFile` returns once the call ends.
  The 5 s-cap broker test runs no slower when it passes, which meets the record's requirement; only its trailer is wrong (F2).
- Trailers of 2a354a808: Root-Cause names the shared cap, which is the defect the diff removes.
  The first two Loosened-Check trailers match the diff and the quoted figures; the third is F2.

## Rejected

- No other candidate findings were raised. The code-correctness and code-scope lenses reported none.
