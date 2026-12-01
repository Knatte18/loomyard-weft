---
dispositions:
  - id: F23
    disposition: fixed
  - id: F24
    disposition: fixed
---

## Changes

Commit `9772056c3` fixes F23 and F24 together, since both change `internal/hubregistry/area_test.go` and the areaengine test files.
A follow-up commit repairs the gate finding: the package doc line in `internal/testkit/prockit/prockit.go` reached 120 characters, so it is split into two sentences, one per line.

- Created `internal/testkit/prockit` (`prockit.go`) with a package doc, `WriteEntry` (moved from `writeProcEntry`) and `Recording` (`//go:embed testdata/*.txt`). It imports only the standard library and `testing`.
- Moved `internal/areaengine/testdata/` to `internal/testkit/prockit/testdata/` with `git mv`.
- Copied the operator's five recordings byte for byte as `cgroup-area-pane-scope.txt`, `cgroup-other-area-scope.txt`, `cgroup-area-deleted-scope.txt`, `cgroup-other-area-deleted-scope.txt` and, after the parent's message 4503, `cgroup-hubregistry-pane-scope.txt`.
- Rewrote `SOURCES.md`: a row per new recording naming its command, the date, kernel and systemd versions, and a closing sentence that no cgroup without a v2 line is recorded.
- `inside_test.go`: deleted the hand-written constants, `recording` and `writeProcEntry`; every file is read through `prockit.Recording` and written through `prockit.WriteEntry`; removed the three `cgroupOfV1Only` rows and the file header now says every status and cgroup file is a recording.
- `inside_linux_test.go`: reads recordings through `prockit.Recording`; one row per new recording against `/proc/self/cgroup`.
- `hubregistry/area_test.go#TestAreaOff`: builds its proc root with `prockit.WriteEntry` and `cgroup-hubregistry-pane-scope.txt`.

Red-check: `TestAreaOff/NoAreaFileWithAProcessInAScopeOfTheKeyIsOn`, run through `lym gate test --tier 0 ./internal/hubregistry -- -run TestAreaOff` with `areaOff` stubbed to answer `true, nil` without the `ScopeHoldsProcess` call, failed with `AreaOff() = true, <nil>; want false, nil`.
`hubregistry.go` was restored; `git status` shows no change to it.
The moved areaengine rows keep their assertions and only change where the cgroup text comes from; they were not red-checked.

The tier0 gate over `./internal/areaengine ./internal/hubregistry ./internal/testkit ./internal/testkit/prockit` passed: 111 passed, 0 failed, 2 skipped.

A later verify run failed `internal/gatecli.TestFarmRunPassIsCarried` (`farmrun_integration_linux_test.go:814`).
The branch changes nothing under `internal/gatecli` (`git diff main...HEAD -- internal/gatecli` is empty), and the test passes alone through `lym gate test --tier 1 ./internal/gatecli -- -run TestFarmRunPassIsCarried`.
The failed record shows a farm run that took 24s on a loaded host against 6.6s alone, so I made no change and read it as a timing failure unrelated to this round.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, `area_test.go` header does not mention the recording: the header stays true, so no change.
- fix-consistency, LOW, the `errNoUnifiedCgroup` skip in `ScopeHoldsProcess` has no test: same as the fix-proposal finding below.
- fix-consistency, LOW, `internal/testkit/doc.go` names no `prockit`: it lists no kit that is not exempt, so nothing is stale; no change.
- fix-proposal, MEDIUM, the removed `cgroupOfV1Only` rows leave the `errNoUnifiedCgroup` skip untested: deferred, see below.
- fix-proposal, LOW, an exported kit helper imports `testing`: the gate accepts it; no change.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

- The `errNoUnifiedCgroup` skip in `ScopeHoldsProcess` (`internal/areaengine/inside.go`) has no test after the review's fix removed the three `cgroupOfV1Only` rows.
  This host has no v1 hierarchy, so no recording can supply the line, and a hand-written line needs a decision-record entry admitting it.
  Parent: either accept the gap, or add an entry admitting one hand-written v1-only row.

## Rulings

None.
