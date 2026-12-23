loom halted failed at Code-Burler-Review

```
shedadapters: Code-Burler-Review (burler-review): round 1 attempt 1: review: burler: fork "/home/knatte/.claude-account1/projects/-home-knatte-Code-loomyard-LYMHUB-retro-reads-every-account/63047d71-6c5b-4592-a7cf-b0b82b86f6f2/subagents/agent-ad6a43636e530fe88.jsonl" ran a git-mutating command ("O=$PWD/.scratch/gitcheck-code-correctness; S=$PWD/tools/retro/retro.sh; W=$(git worktree list --porcelain | awk 'NR==1{print $2}')-weft\nfor s in tent-out-1-exits session-windows-and-env scribe-skill-switch; do t=$(git -C \"$W\" for-each-ref --sort=-creatordate --count=1 --format='%(refname:short)' \"refs/tags/archive/$s/\"); git -C \"$W\" ls-tree -r --name-only \"$t\" -- _lym/usage | grep -E '/session-[^/]*\\.json$' | while read -r p; do git -C \"$W\" show \"$t:$p\" | jq -c --arg slug \"$s\" '{slug: $slug, session: .session_id, row: (.row // \"\"), role: (.role // \"\"), model: (.model // \"\"), cost: .cost_usd}'; done; done > \"$O/old.jsonl\"; cmp \"$O/old.jsonl\" \"$O/out/usage.jsonl\" && echo same-usage\nd=.scratch/gitcheck-code-correctness; mkdir -p $d/_lym/usage\nfor i in 1 2 3; do printf '{\"session_id\":\"u%s\",\"row\":\"R\",\"cost_usd\":null}' $i > $d/_lym/usage/session-u$i.json; done\ngit -C $d add _lym; git -C $d -c user.name=a -c user.email=a@b commit -qm a; git -C $d tag archive/x/1\nprintf '{\"session_id\":\"u1\",' > $d/_lym/usage/session-u1.json; git -C $d add _lym; git -C $d -c user.name=a -c user.email=a@b commit -qm b; git -C $d tag archive/y/1\nE=$(printf %s \"$O/hub/x\" | sed 's/[^A-Za-z0-9]/-/g')\nA='{\"type\":\"assistant\",\"timestamp\":\"1\",\"message\":{\"id\":\"m1\",\"content\":[]}}'; B='{\"type\":\"assistant\",\"timestamp\":\"2\",\"message\":{\"id\":\"m2\",\"content\":[]}}'\nmkdir -p \"$O/pa/$E/u1/subagents\" \"$O/pb/$E/u1/subagents\"\necho \"$A\" > \"$O/pa/$E/u1.jsonl\"; printf '%s\\n%s\\n' \"$A\" \"$B\" > \"$O/pb/$E/u1.jsonl\"; touch -d 2020-01-01 \"$O/pa/$E/u1.jsonl\"\necho \"$A\" > \"$O/pa/$E/u1/subagents/agent-a1.jsonl\"; echo \"$A\" > \"$O/pb/$E/u1/subagents/agent-a2.jsonl\"; : > \"$O/pb/$E/u2.jsonl\"; echo \"$A\" > \"$O/pa/$E/u3.jsonl\"\necho \"== x\"; PROJECTS=\"$O/pa:$O/pb\" HUB=\"$O/hub\" RECORDS=\"$O\" bash $S $d/ox x; echo \"exit $?\"; jq -c '[.session,.kind,.turns,.cost]' $d/ox/sessions.jsonl; sed -n 5,14p $d/ox/figures.md\necho \"== y malformed\"; PROJECTS=\"$O/pa:$O/pb\" HUB=\"$O/hub\" RECORDS=\"$O\" bash $S $d/oy y; echo \"exit $?\"; ls $d/oy\nchmod 000 \"$O/pa/$E/u3.jsonl\"; echo \"== unreadable\"; PROJECTS=\"$O/pa:$O/pb\" HUB=\"$O/hub\" RECORDS=\"$O\" bash $S $d/oz x; echo \"exit $?\""), counted as a state-changing git command outside every repository the fork created, run in $d, a path holding a $ the audit did not expand — a fork must never run a state-mutating git command that may change a repository it did not create; way forward: inspect the target's working tree, HEAD, branches, tags and remotes for what the fork changed, undo it, and resume the run
```

producer: Code-Burler-Review
state: failed
anomaly: producer-hard-failure
history_entries: 9
trace_file: /home/knatte/Code/loomyard-LYMHUB/retro-reads-every-account/.lym/logs/trace-20261223T173307Z-31dba29338bff4e9-3002794.log

history:
- Preflight / done / 2026-12-23T17:26:58Z
- Record-Write / done / 2026-12-23T17:27:00Z
- Drift-Baseline / skipped / 2026-12-23T17:27:01Z
- Drift-Await / skipped / 2026-12-23T17:27:03Z
- Drift-Expect / skipped / 2026-12-23T17:27:04Z
- Darn-Write / stuck / 2026-12-23T17:30:29Z
- Darn-Write / done / 2026-12-23T17:32:34Z
- Drift-Verify / skipped / 2026-12-23T17:32:36Z
- Code-Bouncer / stuck / 2026-12-23T17:33:06Z / routed to Code-Burler-Review
