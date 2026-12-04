No findings.

**F1 (`rig.records(t)` in the exit-code `Fatalf`).**
- `farmRig.records` is at `internal/gatecli/farmrun_integration_linux_test.go:292`, in package `gatecli`. The `farmRig` method set is visible from the closure.
- A read error ends the test through its own `t.Fatal` before `Fatalf` runs. That still names the cause, so no diagnosis is lost.
- The `%+v` on a slice of `RunRecord` compiles and prints. The sibling test's calls that expect exit 1 do not reach this branch, because `code == want` there.
- The one new coupling is that an unexpected exit now reads the records directory. The review already rejected that as a concern.

**F2 (change description).**
- Reading the review's claims and the final text, I found no contradiction. The "two routes" wording matches the review's cited behaviours.
- `lym loom validate-description` returned `ok: true`.
- I did not re-read the cited `farmroute.go` or `run.go` lines, so those claims rest on the review.

Tool calls:
1. `grep` for the `farmRig.records` definition. My context did not hold the helper, and I needed its package, signature and failure behaviour to check the F1 proposal.

No throwaway repositories created.
