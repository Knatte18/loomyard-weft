# An agent started from Reed's agent button gets no creel mail while it waits

`reed-agent-misses-creel-mail` · Note · bug, creel, reed

## Seen (orch, 2026-12-05)

The operator started `ly:temp` with the agent button in Reed. Its launch carries the creel hooks, and a `lym creel hook-wait claude` waiter ran under it from 14:18:32Z.
The orch posted #5977 to `ly:temp` at 14:19:48Z with `--expect-reply`. `lym creel log --id 5977` showed only `posted`: no delivery and no read, minutes later.
`lym tender status` meanwhile showed `ly:temp` as busy since 14:19:02Z while its waiter was live.

## Idea

Find why the waiter of a Reed-button agent does not take mail addressed to the strand name it was launched with, and deliver it as to any other strand, with a test that posts to such a strand and sees it delivered.