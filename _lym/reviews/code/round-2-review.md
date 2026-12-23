---
verdict: APPROVED
findings:
  - id: F1
    carries: F8
    severity: LOW
    class: scope
    location: contracts/specs/gate-timed-host-spec.md:17
    summary: "The rule `lym gate timed-host-rule` prints still reruns a whole timing comparison with `--host local` when the farm cannot run one side; the arbiter ruled the replacement in scope, and no commit of the range changes the file."
    fix: "In contracts/specs/gate-timed-host-spec.md, replace the sentence on lines 17-18, `When the farm cannot run one side of a comparison, the whole comparison, its earlier calls included, runs again with --host local.`, with one that says: when the farm cannot run one side of a comparison, the comparison is reported to the parent, and no call of it runs again on another host. Keep the sentence after it, which opens `The farm cannot run a side whose --host farm call runs host local for a bar the gate names`, and keep line 8, which allows `--host local` when no farm serves the package or the decision record names local times. The ruling reads: `In scope: in contracts/specs/gate-timed-host-spec.md, replace the sentence that reruns the whole comparison with --host local by a report to the parent, keeping the lines that say when the farm cannot run a side; keep the earlier line that allows --host local when no farm serves the package or the decision record names local times, since it picks the host before any farm run and is no fallback.` Add no test: the change is to static prose."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: open
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
---

### [LOW] The timed-host rule still falls back to the hub's machine

**Location:** contracts/specs/gate-timed-host-spec.md:17

**Issue:** The Goal says a gate run never falls back to `--host local` and no way forward names it.
The spec still tells a session to rerun the whole comparison with `--host local` once the farm cannot run one side.
The arbiter's ruling on the earlier finding asks for a report to the parent instead.
The ruling's premise holds: line 8 picks the host before any farm run, while lines 17-18 are the fallback.
Until the sentence changes, the change description's claim that no way forward of a farm failure names `--host local` does not hold for this rule.

## Verdicts on the focus directive

- **How a farm run can end.**
  - A failed command with no results file judges the code, unless a crash signal, a shortage marker, a guard or a cap explains it.
  - A missing file beside exit 0 stays a farm fault, as the earlier round settled.
  - A slice-pressure stop in the rerun is a farm fault whatever ended the first attempt.
  - A crash in the rerun alone stays judged, as the earlier round settled.
  - A shortage beside a failed build with no marker of its own judges the code on a `go-json` tier.
    The JUnit and vstest counters set no `build` mark, so a build failure beside a marker still reads as a farm fault there.
    That needs both in the attempt and its rerun, so it is no blocking defect.
- **A tree that does not build or collect.**
  It reaches a fixer: `faultedOnFarm` returns false for it, `unjudgedRuns.add` counts it as judged, and no farm fault line is printed.
- **The cache fault pattern.**
  - It matches cgo's `_cgo_*.go` and `*.cgo1.go` files in a build's work directory, and the build cache's own objects.
  - A tree's own file has no such path, so a tree failure does not match.
  - A `.cgo1.go` file cut after its `//line` directive reports the source's path and is not matched.
    The drop of entries written while the root was low covers that case.
  - The caller's text no longer claims that the farm dropped the entries.
- **Texts and comments.**
  Those in the docs, `internal/gatecli` and `internal/webstercli/verify.go` agree with the code for a pinned call.
  The timed-host spec is the one that does not, as the finding above says.

Checked by running: the changed packages of `internal/gatecli`, `internal/landingshed`, `lymnet/farmserve` and `lymnet/farmcore` pass `go vet`,
and `lym gate test --tier 0 ./internal/gatecli` over the rerun-cause, closing-line, placement and farm-attempt tests passed on the farm.
