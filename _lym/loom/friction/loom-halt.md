loom halted failed at Discussion-Burler-Review

```
shedadapters: Discussion-Burler-Review (burler-review): round 1 attempt 1: review: burler: fork "/home/knatte/.claude-account2/projects/-home-knatte-Code-loomyard-LYMHUB-hubforge-pair-templates/bb3c06e2-36a0-4355-8172-d71f211bf5ef/subagents/agent-a8fa74ce4149020b1.jsonl" ran a git-mutating command ("d=/home/knatte/Code/loomyard-LYMHUB/hubforge-pair-templates/.scratch/gitcheck-existing-paths; git init -q --bare $d/o.git && git init -q -b main $d/w && git -C $d/w -c user.email=a@b -c user.name=a commit -q --allow-empty -m one && git -C $d/w remote add origin $d/o.git && git -C $d/w config remote.origin.fetch '+refs/lym/heads/*:refs/remotes/origin/*' && git -C $d/w push -q origin HEAD:refs/lym/heads/main && git -C $d/w config branch.main.remote origin && git -C $d/w config branch.main.merge refs/lym/heads/main && git -C $d/w -c user.email=a@b -c user.name=a commit -q --allow-empty -m two && git -C $d/w push -q --force origin HEAD:refs/lym/heads/main && git -C $d/w for-each-ref refs/remotes && git -C $d/w rev-parse HEAD @{u} && git -C $d/w status -sb | head -1; rm -r /home/knatte/Code/loomyard-LYMHUB/hubforge-pair-templates/.scratch/gitcheck-existing-paths"), counted as a push under or after a git config key, or unexpanded text that may hold one, that may redirect it — a fork must never run a state-mutating git command that may change a repository it did not create; no target change was found: the audit found no write or edit call and no state-changing git command outside a repository a fork created, and the push from /home/knatte/Code/loomyard-LYMHUB/hubforge-pair-templates/.scratch/gitcheck-existing-paths/w went to a destination the audit could not place; way forward: check that destination is neither the target's repository nor one of its remotes, and resume the run
```

producer: Discussion-Burler-Review
state: failed
anomaly: producer-hard-failure
history_entries: 2
trace_file: /home/knatte/Code/loomyard-LYMHUB/hubforge-pair-templates/.lym/logs/trace-20261218T070428Z-b112dbb74a480304-1762944.log

history:
- Discussion-Write / done / 2026-12-18T07:04:02Z
- Discussion-Bouncer / stuck / 2026-12-18T07:04:26Z / routed to Discussion-Burler-Review
