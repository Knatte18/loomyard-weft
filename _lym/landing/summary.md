# Measure tier1 and tier2 on Septim against Neve's run records

Adds `docs/research/gate/septim-gate-measure.md` and its index line.
No code changes.

The report answers whether running `tier1` and `tier2` on Septim's WSL2 is fast enough to be worth building:
yes, from the numbers, with WSL2 on NAT networking.

- On an idle Septim with an empty build cache, `tier1` took 136 s and `tier2` 80 s.
- Neve's recorded runs with a warm build cache had medians of 237 s and 100 s, and of 170 s and 82 s when lightly loaded.
- Mirrored networking made `tier1` take 725 s, because connects to closed ports hung.
- Under NAT, 52 `tier1` test entries failed, all because `jq` is missing on Septim; `tier2` had no failure.
- The warm Septim runs were answered from Go's test-result cache and say nothing about test speed.

## Design decisions

These depart from the requested measurement; none is recorded outside this description and the report.

- **No measurement run on Neve**, by the operator's decision.
  Neve's figures come from its run records, which hold neither CPU time nor load average and no cold run.
  The report gives the number of overlapping runs as the load.
- **Septim ran twice.** The first attempt, under mirrored networking, was cut by a WSL2 shutdown.
  All four runs were repeated under NAT, beyond the eight-run cap, which was lifted for this.
- **No `LYM_PREBUILT_LYM` on Septim.** The report states the bias and times one build of `lym` to size it.

## Left on the machines

Septim's `~/go/pkg/mod` grew from 173 MB to 233 MB.
Neve's `/home/knatte/.cache/septim-gate-measure` (655 MB), from an aborted run, still needs deleting.

## Merge danger

**Door:** two-way
**Blast radius:** docs
