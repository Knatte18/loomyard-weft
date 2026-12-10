loom halted failed at Discussion-Burler-Review

```
shedadapters: Discussion-Burler-Review (burler-review): round 1 attempt 1: review: burler: fork "/home/knatte/.claude-account1/projects/-home-knatte-Code-loomyard-LYMHUB-sonnet-fan-bench-b3/1f49ed8c-2593-4440-a321-496a75fe785d/subagents/agent-a82f88cb20a0d334f.jsonl" ran a git-mutating command ("mkdir -p .scratch/gitcheck-bound-breaker && R=.scratch/gitcheck-bound-breaker; git -C $R init -q -b main o && git -C $R/o config user.email a@b && git -C $R/o config user.name a && mkdir -p $R/o/proj && printf 'bin/\\n' > $R/o/proj/.gitignore && echo a > $R/o/proj/a.txt && git -C $R/o add -A && git -C $R/o commit -qm base && mkdir -p $R/o/proj/bin && echo built > $R/o/proj/bin/x && echo \"--before delete:\"; git -C $R/o status --porcelain --ignored; git -C $R/o rm -rq proj/.gitignore proj/a.txt && git -C $R/o commit -qm del && echo \"--after delete:\"; git -C $R/o status --porcelain --ignored; git -C $R/o check-ignore -v proj/bin/x; echo \"check-ignore exit $?\"; git check-ignore -h 2>&1 | head -12; echo ---; git -C $R init -q --bare h.git; git -C $R/o push -q $(pwd)/$R/h.git main; git -C $R clone -q h.git c1; git -C $R clone -q h.git c2; git -C $R/c2 -c user.email=x@y -c user.name=x commit -q --allow-empty -m hand; git -C $R/c2 push -q origin main; git -C $R/c1 pull -q --ff-only; echo \"reflog after pull:\"; git -C $R/c1 reflog main | head -3; git --version"), counted as a push to a URL or path outside every repository the fork created — a fork must never run a state-mutating git command that may change a repository it did not create; no target change was found: the audit found no write or edit call and no state-changing git command outside a repository a fork created, and the push from $R/o went to a destination the audit could not place; way forward: check that destination is neither the target's repository nor one of its remotes, and resume the run
```

producer: Discussion-Burler-Review
state: failed
anomaly: producer-hard-failure
history_entries: 4
trace_file: /home/knatte/Code/loomyard-LYMHUB/sonnet-fan-bench-b3/.lym/logs/trace-20261210T145632Z-9a4b8d06d6380ce1-1650368.log

history:
- Preflight / done / 2026-11-27T12:41:10Z
- Motif / done / 2026-11-27T12:41:10Z
- Discussion-Write / done / 2026-11-27T12:54:12Z
- Discussion-Bouncer / stuck / 2026-11-27T12:54:47Z / routed to Discussion-Burler-Review
