# Push per hub per interval: one git push per remote carrying every owed branch

`push-per-hub` · Task · enhancement, fabric · running · Code-Burler-Review

## What was seen (operator, via norce:orch on OSL-1046, 2026-12-09)

NORCE's gateway blocks GitHub traffic from OSL-1046 as a brute-force attack;
IT has added exceptions twice (2026-11-27 and 2026-12-09) and asks for fewer pushes.
The runpusher keeps one lock and one interval timer per target (`fabric.push_interval_s`, 60 s, since 3fb0787e3),
so with several runs in several hubs each branch pushes on its own minute and the machine opens many connections.
The remote-tracking reflogs of every hub on OSL-1046 since 2026-12-01 show 38.7 successful pushes per active hour on average
and 125 in the busiest hour, an undercount since deleted task branches lose their reflog.

## What was decided (operator, 2026-12-09)

- Gather pushes per hub: one round per hub per interval,
  with one `git push` per remote repository carrying every owed branch of that repository
  (the code repository, and the records repository with the board), instead of one push per branch.
- The interval stays short, about 1-2 minutes: unpushed commits are lost if the machine dies,
  and other machines in cross-machine projects do not see them.
  Raising `fabric.push_interval_s` per branch is not the answer.

## Idea

- One hub-level push round replaces the per-target timers: each interval it collects every branch owed a push in each repository
  and pushes them together with one refspec list per remote.
- A refused ref in the batch is retried alone or in the next round, without holding back the other refs.
- An immediate push a landing or teardown needs today still happens, but joins or starts the round rather than opening its own connection.
- A test shows several owed branches of one repository going out in one push per round.
