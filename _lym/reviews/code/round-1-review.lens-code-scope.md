```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the goal points of the board entry.

**Decisions** (the record holds the board entry alone; it has no `Added after Discussion` entries):
- G1: refuse `--host farm` on a tier the farm cannot take and name the reason, or at least print that the run stays local and why.
- G2: weigh whether a shared build could run on the farm for a .NET hub.

**Per change:**
- C1, `farmBar` in `internal/gatecli/farmroute.go:119-162`: the routing check now returns a reason string instead of a bool. Traces to G1, because it supplies the "why".
- C2, `asksForFarm` in `internal/gatecli/farmroute.go:164-168` and the print in `runGreenAware` at `internal/gatecli/run.go:612-616`: this prints the stays-local line with the reason. Traces to G1, the "print that the run stays local and why" route.
  - It also fires when `beam.gate_host` names the farm. That is a modest widening of "`--host farm`", but the caller expects the farm in the same way, so I read it as within G1.
- C3, the new tier leaf constants in `internal/gatecli/keynames.go:22-31`: C1 forces these, since its reasons cite those keys.
- C4, `TestFarmBar` in `internal/gatecli/farmroute_test.go`: C1 forces this. It reworks the old routing test for the new return value and adds a row for each new reason.
- C5, the two lines added at `internal/gatecli/doc.go:509-510`: C2 forces these, since they document the new line.

**Per decision:**
- G1: built by C1 and C2, with C3, C4 and C5 following from them. The writer chose the notice over the refusal, which the entry allows ("or at least print"). The summary's "Notice, not refusal" design decision gives the reason.
- G2: no code change builds it. That is correct, because the entry asks only to weigh it. The weighing is in `_lym/landing/summary.md`, under the design decision "No shared build on the farm". The record's `## Decisions` section is empty, so the summary is the only place it is written down. That is not a scope finding.

**Findings:** none. Every change traces to G1 or is forced by a traced change, and neither goal point is left unaddressed.

Tool calls: none. My inherited context already held the diff, the decision record, the summary and the commit messages.
