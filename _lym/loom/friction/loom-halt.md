loom halted failed at Discussion-Burler-Review

```
shedadapters: Discussion-Burler-Review (burler-review): round 2 attempt 2: review: burler: fork "/home/knatte/.claude-account2/projects/-home-knatte-Code-loomyard-LYMHUB-recipe-config-by-recipe/4f5f8fd2-d00a-49ac-8996-7695d5a4749c/subagents/agent-ac251ab3fa7ab8265.jsonl" ran a git-mutating command ("cd /home/knatte/Code/loomyard-LYMHUB/recipe-config-by-recipe\nmkdir -p .scratch && git init -q .scratch/gitcheck-bound-breaker && G=\"git -C .scratch/gitcheck-bound-breaker -c user.email=a@b -c user.name=t\"\nD=.scratch/gitcheck-bound-breaker\nprintf 'implementer: weaver\\n' > $D/tapestry.yaml; printf 'x\\n' > $D/other; $G add -A; $G commit -qm base\n$G branch pair\n# main: walk moves\ngit -C $D rm -q tapestry.yaml; printf 'implementer: weaver\\n' > $D/jacquard.yaml; $G add -A; $G commit -qm main-move\n$G checkout -q pair\nprintf 'implementer: weaver\\nplan:\\n    max_bounces: 3\\n' > $D/tapestry.yaml; $G commit -qam pair-tune\ngit -C $D rm -q tapestry.yaml; printf 'implementer: weaver\\nplan:\\n    max_bounces: 3\\n' > $D/jacquard.yaml; $G add -A; $G commit -qm pair-move\n$G merge main -m m 2>&1 | tail -3; git -C $D status --short; cat $D/jacquard.yaml\necho ===CASE2: main tuned after branch point\n$G checkout -q main; $G checkout -q -b main2 HEAD~1\nprintf 'implementer: weaver\\nparts:\\n    max: 4\\n' > $D/tapestry.yaml; $G commit -qam main-tune\ngit -C $D rm -q tapestry.yaml; printf 'implementer: weaver\\nparts:\\n    max: 4\\n' > $D/jacquard.yaml; $G add -A; $G commit -qm main2-move\n$G checkout -q -b pair2 pair~0 2>/dev/null; $G reset -q --hard pair; $G merge main2 -m m2 2>&1 | tail -3; git -C $D status --short; cat $D/jacquard.yaml"), counted as a state-changing git command outside every repository the fork created — a fork must never run a state-mutating git command that may change a repository it did not create; way forward: inspect the target's working tree, HEAD, branches, tags and remotes for what the fork changed, undo it, and resume the run
```

producer: Discussion-Burler-Review
state: failed
anomaly: producer-hard-failure
history_entries: 6
trace_file: /home/knatte/Code/loomyard-LYMHUB/recipe-config-by-recipe/.lym/logs/trace-20261202T125700Z-5173aa16a2695231-2003489.log

history:
- Discussion-Write / done / 2026-12-02T12:41:49Z
- Discussion-Bouncer / stuck / 2026-12-02T12:42:16Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-02T12:49:03Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-02T12:55:37Z / routed to Discussion-Bouncer
- Discussion-Bouncer / awaiting / 2026-12-02T12:56:06Z
- Discussion-Bouncer / stuck / 2026-12-02T12:56:59Z / routed to Discussion-Burler-Review
