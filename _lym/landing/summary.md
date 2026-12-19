# Give the CPU cost allowance a second of slack over the factor

A touched Go test package whose CPU time rose a fraction of a second past what `gate.package_cpu_factor` allows over its baseline failed the cost ratchet, even when every test passed.
CPU time sampled on a loaded shared host varies by that much between runs of the same tests, so such a rise is noise.

The CPU allowance in `internal/gatecli/ratchet.go` is now the baseline times the factor plus one second.
It was the larger of the two, which left no absolute slack once a baseline passed two seconds.
With a factor of 1.5, a package with a 4.7 s baseline is now allowed 8.05 s instead of 7.05 s, so a measured 7.2 s passes without a re-run.
The counts, such as git calls and processes, keep their own margin and floors as before.

A cost finding now records whether the re-run measured every rise past its allowance again, as `repeated` in the run record's `CostOverrun`.
`gateslot.CostFindingLine` says so: `in its run and again in its re-run`, or `in its run, and its re-run could not measure every rise again`, such as when the re-run judged no cost of the package or ran on a machine with no CPU baseline of it.
The finding lines are quoted into the note of a stopped run, so the operator can tell a repeated rise from a single sample.

Closes #508

## Design decisions

- The issue offered two remedies: re-measure before failing, or an absolute slack added to the ratio.
  The ratchet already re-runs a touched package past its baseline and fails it only on the measures past their allowance in both runs, and a loaded host's repeated CPU rise already passes unconfirmed.
  The overshoots it reports passed both samples by 0.1 to 0.4 s on hosts that were not loaded, so the missing piece is the slack, which this change adds.
- The slack is one fixed second, not a config key: it is the noise of one sample of CPU time, which does not depend on the hub.
- A rise of several seconds still fails. The issue's 46.8 s against a 29.2 s baseline is 1.6 times the baseline, past the 44.8 s the factor and slack allow, and it is reported as repeated when its re-run measured it again.
- The halt note's wording comes from the finding line itself, so no stop site changed.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
