loom halted failed at Code-Burler-Fix

```
shedadapters: Code-Burler-Fix (burler-fix): round 1 attempt 1: fix: burler: twill fixer fork "/home/knatte/.claude-account2/projects/-home-knatte-Code-loomyard-LYMHUB-agents-never-write-autorun-files/3e39f0b5-70c1-45c6-bb51-93505996940c/subagents/agent-ad7d048d6246d3e17.jsonl" ran a git-mutating command ("d=.scratch/gitcheck-fix-proposal; git init -q .scratch/gitcheck-fix-proposal && git -C $d -c user.name=a -c user.email=a@b commit -q --allow-empty -m base && sha=$(git -C $d rev-parse HEAD) && git -C $d config -f .gitmodules submodule.x.path .vscode && git -C $d config -f .gitmodules submodule.x.url ./x && git -C $d config -f .gitmodules submodule.x.ignore all && git -C $d add .gitmodules && git -C $d update-index --add --cacheinfo 160000,$sha,.vscode && git -C $d -c user.name=a -c user.email=a@b commit -q -m link && echo '--- diff' && git -C $d diff --name-only --no-renames HEAD~1 HEAD && echo '--- tree' && git -C $d ls-tree -r --name-only HEAD"), counted as a state-changing git command outside every repository the fork created — a fork must never run a state-mutating git command that may change a repository it did not create; way forward: inspect the target's working tree, HEAD, branches, tags and remotes for what the fork changed, undo it, and resume the run
```

producer: Code-Burler-Fix
state: failed
anomaly: producer-hard-failure
history_entries: 9
trace_file: /home/knatte/Code/loomyard-LYMHUB/agents-never-write-autorun-files/.lym/logs/trace-20261213T133342Z-f4d50100e733ac4d-2532168.log

history:
- Preflight / done / 2026-12-13T13:11:42Z
- Record-Write / done / 2026-12-13T13:11:43Z
- Drift-Baseline / skipped / 2026-12-13T13:11:44Z
- Drift-Await / skipped / 2026-12-13T13:11:44Z
- Drift-Expect / skipped / 2026-12-13T13:11:44Z
- Darn-Write / done / 2026-12-13T13:27:11Z
- Drift-Verify / skipped / 2026-12-13T13:27:12Z
- Code-Bouncer / stuck / 2026-12-13T13:27:39Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-13T13:33:41Z / routed to Code-Burler-Fix
