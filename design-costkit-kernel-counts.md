# Count I/O, page faults and context switches per test package

`costkit-kernel-counts` · Task · enhancement, testkit, gate · running · Code-Burler-Review

## Seen

`internal/testkit/costkit` holds each test package to its baseline in git calls, processes, tmux servers, sleep seconds and CPU time.
CPU time rises with the machine's load: in run `tented-stuck-writer-no-revive`,
`internal/tendercli` read 6.6 CPU seconds over a baseline of 3.8 while its git calls rose only from 1,228 to 1,235,
and the same tests' tier1 run cost 3.86 s.
Wall and CPU time also differ between Neve, Septim and OSL46.

## What to build

costkit adds counts the kernel keeps for a process's children, with no root and on every Linux and WSL2 machine:
bytes and calls of read and write from `/proc/self/io` (`rchar`, `wchar`, `syscr`, `syscw`),
minor and major page faults and voluntary and involuntary context switches from `getrusage(RUSAGE_CHILDREN)`.
The test binary makes itself a child subreaper with `PR_SET_CHILD_SUBREAPER`, so a daemonized child such as a tmux server is reaped and counted.
`lym test cost:` lines, `package-baselines.json` and `lym gate report`'s `package_costs` carry the new counts.
CPU time stays a count compared on the same machine only.

## Measure

Run one package's tier2 ten times on Neve with `--host local`, at most once more if a run fails,
and report each count's spread across the ten runs beside CPU time's, under `docs/research/`.
Gate the new counts only once their spread is known; until then they are recorded and reported, not gated.
