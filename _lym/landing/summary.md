# Study what the shed, webster and loom test cuts stopped catching

Three landings removed about 31,000 net test lines from the shed, webster and loom packages.
This change adds `docs/research/test-cut-fault-study.md` and its entry in `docs/research/README.md`.
The study put 60 small faults into the production code, one at a time,
and counted how many the tests catch before each cut and after it.
It changes no code and no test.

| Group | Caught before | Caught after |
|---|---|---|
| shed | 19 of 20 | 19 of 20 |
| webster | 17 of 20 | 15 of 20 |
| loom | 14 of 20 | 14 of 20 |

- A difference of one or two faults in a group of 20 is no finding, so the counts show no loss.
- One lost fault still shows a real gap: no test holds that `RecordBatch` refuses while a merge is in progress.
  The pure rule kept its table, but nothing checks that the verb asks it.
  The report names the two rows that close the gap.
- The other lost fault, `accept-audit`'s `next` field, was named as dropped by the cut itself.
- Four critical faults were missed on both sides, so those gaps are older than the cuts.
- The keep rule planned for the next test cut can stay, with two additions:
  a wrong record or run state counts as a risk, and a refusal is judged once per verb that must make it.

## Design decisions

- The faults were chosen from production code alone and committed before any run and before any test was read.
- A fault counts as caught only when a named test fails that passes without the fault.
- The slowest tests, those over a real tmux server, were left out;
  the report says which missed faults they could touch.
- The gaps are reported and not fixed here.

## To check

- The loss of the same refusal in `recover-batch` comes from reading the tests; no fault was run there.

## Merge danger

**Door:** two-way
**Blast radius:** docs
