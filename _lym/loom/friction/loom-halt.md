loom halted failed at Plan-Burler-Fix

```
shedadapters: Plan-Burler-Fix (burler-fix): round 3 attempt 3: fix: burler: twill fixer fork "/home/knatte/.claude-account1/projects/-home-knatte-Code-loomyard-LYMHUB-tent-git-shim-broker/2021f499-264e-479c-b68a-f551a9b4789c/subagents/agent-a6ba05b1732b3a1a3.jsonl" ran a git-mutating command ("d=.scratch/gitcheck-fix-claims; git init -q $d; git -C $d -c user.name=a -c user.email=a@b commit -q --allow-empty -m one; git -C $d -c user.name=a -c user.email=a@b commit -q --allow-empty -m two; : > $d/f; git -C $d add f; git -C $d -c user.name=a -c user.email=a@b commit -q -m three; echo \"[hard --]\"; git -C $d reset --hard HEAD~1 --; git -C $d log --format=%s -1; git -C $d reset -q --hard 'HEAD@{1}'; echo \"[mixed --]\"; git -C $d reset HEAD~1 --; git -C $d log --format=%s -1; git -C $d reset -q --hard 'HEAD@{1}'; echo \"[soft path]\"; git -C $d reset --soft HEAD~1 f; echo $?; git -C $d reset --soft -- f; echo $?; git -C $d reset --hard HEAD~1 -- f; echo $?; echo \"[from outside]\"; a=$d/.git; git --git-dir=$a reset --soft HEAD~1; echo $?; git --git-dir=$a log --format=%s -1; echo \"[rev-parse]\"; git --git-dir=$a rev-parse --verify --quiet 'HEAD^{commit}'; echo $?"), counted as a state-changing git command outside every repository the fork created, run in a directory the audit cannot resolve, after --git-dir, --work-tree, a bare cd or cd - — a fork must never run a state-mutating git command that may change a repository it did not create; way forward: inspect the target's working tree, HEAD, branches, tags and remotes for what the fork changed, undo it, and resume the run
```

producer: Plan-Burler-Fix
state: failed
anomaly: producer-hard-failure
history_entries: 17
trace_file: /home/knatte/Code/loomyard-LYMHUB/tent-git-shim-broker/.lym/logs/trace-20261214T082739Z-39785a4a0925f2c1-1037454.log

history:
- Preflight / done / 2026-12-13T18:40:35Z
- Record-Seed / done / 2026-12-13T18:40:36Z
- Ahead-Check / done / 2026-12-13T18:41:25Z
- Ahead-Await / done / 2026-12-13T18:41:26Z
- Drift-Baseline / skipped / 2026-12-13T18:41:27Z
- Parts-Write / skipped / 2026-12-13T18:41:27Z
- Parts-Plan-Write / skipped / 2026-12-13T18:41:27Z
- Plan-Write / done / 2026-12-13T19:02:54Z
- Plan-Bouncer / stuck / 2026-12-13T19:04:06Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-13T19:15:34Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-13T19:24:29Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-12-13T19:25:03Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-13T19:30:00Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-13T19:34:39Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-13T19:35:50Z
- Dependency-Await / reroute / 2026-12-14T08:21:48Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-14T08:27:38Z / routed to Plan-Burler-Fix
