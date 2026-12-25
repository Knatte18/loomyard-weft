## Goal

```markdown
The operator replaced the CPU of the farm machine Septim on 2026-12-25, a Ryzen 7 9800X3D (8 cores, 16 threads), with a Ryzen 9 9950X3D (16 cores, 32 threads), and asks whether the gates got faster.
Measure the same trees on the new CPU as the hub's gate records hold for the old one, and answer with numbers.

## The old figures

The hub's gate run records, in `gate/runs` under the Bolt checkout's `.lym`, hold each tier run's host, wall seconds, per-package CPU seconds and test counts.
Every record on host `septim` up to 2026-12-25 07:00 +01:00 is from the 9800X3D.
Two landing gates with no other run on the farm when they were placed are the baseline, tier2 of gate key `finalize`, which covers tier0 and tier1:

- task `solid-review-rounds`, started 2026-12-25 00:30: 73 s, 39,734 passed. It landed as `07eeb1630`.
- task `slack-only-answerable`, started 2026-12-25 00:32: 89 s, 39,764 passed. It landed as `1087ffa43`.

Confirm that each landed commit has the tree its gate ran on, as far as the records show, and that the test counts match.
The two baselines are single runs, so also give the median and spread of the passed tier2 `finalize` runs on Septim from 2026-12-24 on, as the noise of the old CPU.

## The runs

The writer runs them from its own worktree tools, each in a checkout of the commit made with `lym fabric add`, never by moving its own branch:

- `lym gate test --gate finalize --no-carry --host farm`, one call at a time.
- On each of the two commits: one warm-up call, which is reported and left out of the comparison, then three measured calls.
- Then one pair of calls started together, one per commit, to show what two slots at once give.

That is at most 10 calls in all, plus at most 2 repeats for a call that ended with no verdict or ran on another host.
Only the tier2 rows are compared; tier4 runs on the caller's machine.
The calls run at once and wait for no quiet machine; the report states the load at each call.

## The report

A short report under `docs/research/` with its preamble and index entry, which holds:

- the answer first: how many percent faster a landing gate is, and whether that is outside the old CPU's noise;
- one table with old and new wall seconds, CPU seconds and test counts for each commit;
- the hardware threads the farm gave the runs, from the farm's connect record or `lym gate status`:
  if it is not 32, say so first, since the runs then do not use the whole CPU;
- the run slots and the RAM root the farm offered;
- the ten packages with the longest wall time, and whether the gate is held up by one long package rather than by CPU;
- any failed test or compiler crash, by name, since a new CPU can also be unstable.

Change no code, no config, no farm setting and nothing on Septim.
Propose at most three next steps, in the report only.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-25): Septim gives WSL 16 of its 32 threads

Decision: Run the planned calls now, with WSL on Septim limited to 16 threads by processors=16 in the operator's .wslconfig, and report them as the 16-thread round. The 9800X3D also gave 16 threads, so this round compares the CPUs at the same thread count. When the round is done, report its figures to the parent and ask whether the limit has been raised. Only if the parent says it has, run the same calls once more as the 32-thread round, with the same cap of 10 calls plus 2 repeats, and compare all three. Otherwise write the report with the 16-thread round alone and name the limit as the first next step. The call refused at 11:31:49 counts as no call.

Rationale: The orch read .wslconfig on Septim on 2026-12-25: 32 hardware threads, 16 given to WSL. Raising it is the operator's decision and restarts WSL.

### Added after Discussion (parent, 2026-12-25): Run the 16-thread pair again, together

Decision: The 16-thread pair is run once more, 2 calls beyond the 10, one per commit, both started from one foreground command that waits for both, with --host farm. The two calls that ran one after the other count as solo runs. The 32-thread round, if the parent opens it, starts its pair the same way. The commit or tree field of the two baseline records 20261224T233133Z-tier2-1726654.json and 20261224T233409Z-tier2-1745004.json may be read, read only. The report on the 16-thread round is written meanwhile, and the 32-thread round still waits for the parent's word that the limit is raised.

Rationale: The entry asks what two slots at once give, and the first pair ran in sequence, so that figure is missing. The entry also asks to confirm the trees from the records, and no lym verb reports the field.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
