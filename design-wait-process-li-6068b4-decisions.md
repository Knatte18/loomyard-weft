# Decide on the waiting-process memory findings

`wait-process-li-6068b4-decisions` · Note · feature

Depends on: [`wait-process-live-after-figures`](design-wait-process-live-after-figures.md)

Report: `docs/research/wait-process-live-after-figures.md`, measured on the installed build `2cf93d863`.

Findings that ask for a decision:

- A waiting `loom step` still holds about 150 MiB (145-147 MiB on the new build within four minutes; 149-168 MiB on builds with the object-cache bound after 10-45 min, against 168-242 MiB before it). The heap does not fall while it waits, so it is not the object cache. Decide: take a heap profile of a waiting `loom step` and cut what it keeps live.
- The dobby (211-218 MiB within 143 s of its exec, 264 MB before) and the board worktree pusher (218-219 MiB within about 100 s, 299 MB before) grow back fast while they work. Decide: profile both while they work, since their peak is what they hold.
- `gate test --gate card` holds 166-170 MiB while it waits on its detached run, while `gate test --wait` and `gate run-detached` fell to about 40 MiB within a minute. Decide: whether a `gate test` waiting on a detached run should release what it loaded before it waits.
- No process that works and then waits had run the new build for more than four minutes. Decide: whether to measure the dobby, the pushers and a waiting step again after hours on this build.