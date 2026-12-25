# Measure the gate times on Septim at 32 threads

`farm-32-threads-gate-times` · Task · research, farm, gate · starting · Worktree-Create

On 2026-12-25 the operator decided to give WSL on the farm machine Septim all 32 hardware threads of its new Ryzen 9 9950X3D, in place of 16.
The orch set `processors=32` in Septim's `.wslconfig` and restarted WSL; `nproc` there gives 32.
Measure the same calls as `docs/research/farm-new-cpu-gate-times.md` did at 16 threads, and add the figures to that report.

## The runs

Two checkouts stand ready, each a plain detached git worktree and not a lym pair:

- `/home/knatte/Code/loomyard-LYMHUB/gate-bench-a` at `07eeb1630`
- `/home/knatte/Code/loomyard-LYMHUB/gate-bench-b` at `1087ffa43`

Change nothing in them, and leave them standing: the orch removes them.
The writer runs every call from its own pane, each with its checkout as the working directory, such as through `env -C <dir>`:

- `lym gate test --gate finalize --no-carry --host farm`, one call at a time.
- On each of the two commits: one warm-up call, which is reported and left out of the comparison, then three measured calls.
- Then one pair, one call per commit, both started from one foreground command that waits for both, such as with `xargs -P 2`.
  Two calls sent in one message run one after the other and are no pair.

That is at most 10 calls in all, plus at most 2 repeats for a call that ended with no verdict or ran on another host.
The calls run at once and wait for no quiet machine; the report states the load at each call.
Only the `tier2` rows are compared.
`tier4` fails in every call, since its two GitHub tests have no DNS on the farm; that is expected and no finding.

## The report

Add the 32-thread round to `docs/research/farm-new-cpu-gate-times.md`, and change its opening so that the answer comes first:

- how much faster a lone gate and a pair of gates are at 32 threads than at 16, and than on the old CPU;
- wall seconds, CPU seconds and test counts for each commit, beside those of the 16-thread round;
- the `-p` Go built with and the threads the farm gave the runs: if they are not 32, say so first;
- the free RAM root before each call and during the pair, as far as `lym gate status` shows it;
- the ten longest packages again, and whether `internal/gatecli` still holds a lone gate up;
- any failed `tier2` test or compiler crash, by name;
- whether the figures speak for more than two run slots, as a next step only.

Change no code, no config, no farm setting and nothing on Septim.
