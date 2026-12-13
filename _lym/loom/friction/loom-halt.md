loom halted failed at Discussion-Burler-Review

```
shedadapters: Discussion-Burler-Review (burler-review): round 1 attempt 1: review: burler: fork "/home/knatte/.claude-account1/projects/-home-knatte-Code-loomyard-LYMHUB-tent-git-writes-via-broker/c2f12207-c715-4ee4-a0b8-e1d79b61a67c/subagents/agent-a41f2ed33763da197.jsonl" ran a git-mutating command ("set -u; B=/home/knatte/Code/loomyard-LYMHUB/tent-git-writes-via-broker/.scratch/gitcheck-bound-breaker; mkdir -p $B && git -C $B init -q main && git -C $B/main -c user.name=t -c user.email=t@t commit -q --allow-empty -m root && git -C $B/main worktree add -q $B/wt -b task 2>&1; W=$B/wt; git --version\nmkdir -p $B/hooks; printf '#!/bin/sh\\nenv | grep -E \"^GIT_(DIR|INDEX_FILE|WORK_TREE|COMMON_DIR|PREFIX|EDITOR|AUTHOR)\" | sort > %s/hookenv.txt\\ngit diff --cached --name-only > %s/hookstaged.txt\\n' $B $B > $B/hooks/pre-commit; chmod +x $B/hooks/pre-commit\necho one > $W/f.txt; git -C $W add f.txt; git -C $W -c user.name=t -c user.email=t@t -c core.hooksPath=$B/hooks commit -q -m a; echo two > $W/f.txt\ngit -C $W -c user.name=t -c user.email=t@t -c core.hooksPath=$B/hooks commit -q -am b; echo \"--- hook env in linked worktree, commit -am:\"; cat $B/hookenv.txt; echo \"--- staged as seen by pre-commit during -am:\"; cat $B/hookstaged.txt\necho \"--- gitlink via update-index with objects read-only:\"; chmod -R a-w $B/main/.git/objects $B/main/.git/refs; git -C $W update-index --add --cacheinfo 160000,0123456789abcdef0123456789abcdef01234567,sub && echo \"index write ok\"; git -C $W write-tree 2>&1 | head -2; git -C $W ls-files -s; chmod -R u+w $B/main/.git/objects $B/main/.git/refs\necho \"--- update-index --cacheinfo blob at arbitrary path w/o objects write:\"; BLOB=$(git -C $W rev-parse HEAD:f.txt); chmod -R a-w $B/main/.git/objects; git -C $W update-index --add --cacheinfo 100755,$BLOB,bin/run.sh && echo ok-exec-entry; chmod -R u+w $B/main/.git/objects\nrm -r /home/knatte/Code/loomyard-LYMHUB/tent-git-writes-via-broker/.scratch/gitcheck-bound-breaker"), counted as a state-changing git command outside every repository the fork created — a fork must never run a state-mutating git command that may change a repository it did not create; way forward: inspect the target's working tree, HEAD, branches, tags and remotes for what the fork changed, undo it, and resume the run
```

producer: Discussion-Burler-Review
state: failed
anomaly: producer-hard-failure
history_entries: 2
trace_file: /home/knatte/Code/loomyard-LYMHUB/tent-git-writes-via-broker/.lym/logs/trace-20261213T151147Z-d947473ecfec763b-3520279.log

history:
- Discussion-Write / done / 2026-12-13T15:10:58Z
- Discussion-Bouncer / stuck / 2026-12-13T15:11:46Z / routed to Discussion-Burler-Review
