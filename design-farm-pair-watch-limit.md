# Run the pair of gates on Septim again and find what holds gatecli up

`farm-pair-watch-limit` · Task · research, farm, gate · starting · Worktree-Create

Depends on: [`farm-32-threads-gate-times`](design-farm-32-threads-gate-times.md)

At 32 threads both gates of the one pair on Septim failed `tier2`, on commits whose pair passed at 16 threads.
13 of the 14 failures were in packages that open file watches.
The orch then read `fs.inotify.max_user_instances` on Septim: it was 128, against 512 on Neve.
On 2026-12-25 at about 12:15 +01:00 it was raised to 512, also in `/etc/sysctl.d/60-lym-farm-inotify.conf` there, with no restart of WSL.

Run the pair again, find what bounds a lone gate, and add both to `docs/research/farm-new-cpu-gate-times.md`.

## The pair

Two checkouts stand ready, each a plain detached git worktree and not a lym pair:

- `/home/knatte/Code/loomyard-LYMHUB/gate-bench-a` at `07eeb1630`
- `/home/knatte/Code/loomyard-LYMHUB/gate-bench-b` at `1087ffa43`

Change nothing in them, and leave them standing: the orch removes them.
The writer runs from its own pane three pairs of `lym gate test --gate finalize --no-carry --host farm`, one call per commit,
each call with its checkout as the working directory.
Both calls of a pair start from one foreground command that waits for both, such as with `xargs -P 2`.
That is 6 calls in all, plus at most 2 repeats for a call that ended with no verdict or ran on another host.
The calls run at once and wait for no quiet machine; the report states the load at each.
Only `tier2` is compared; `tier4` fails in every call, since its two GitHub tests have no DNS on the farm.

Report the wall seconds, CPU seconds and failed tests of each pair beside the pair at 16 threads.
Say whether the watch limit was the cause: the failures are gone, or they are named again.
Three pairs with no failure support two run slots at 32 threads; they say nothing about a third.

## What `internal/gatecli` waits for

`internal/gatecli` runs for 38 of the 52 to 54 s of a lone gate and gained under a second from 16 more threads.
From its code and the test times the gate already records, name the tests that take the most of it,
and what each waits for: a real delay, a process it starts, a lock, or tests that do not run in parallel.
Run no gate for this beyond the calls above.
Propose at most three changes, each with the seconds it could save, and make none of them.

Change no code, no config, no farm setting and nothing on Septim.
