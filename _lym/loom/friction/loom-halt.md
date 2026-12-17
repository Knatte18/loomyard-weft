loom halted failed at Code-Burler-Review

```
shedadapters: Code-Burler-Review (burler-review): round 1 attempt 1: review: burler: fork "/home/knatte/.claude-account1/projects/-home-knatte-Code-loomyard-LYMHUB-lym-dir-outside-anchor/ddded8eb-0ac7-4b34-aa41-ef5dccaee2fe/subagents/agent-a6d91e2502f0a1a1a.jsonl" ran a git-mutating command ("P='[:space:]\"\\\\;&|()'\"'\"'<>`'; B='`'\nDIR='(/r/_lym|/r/\\.lym)'\nDQ='\\\\\"([^\"\\\\]|\\\\[^\"])*'\nUNIT='([^\"\\\\'\"'\"'<]|\\\\[^\"]|'\"'\"'[^'\"'\"']*'\"'\"'|'$DQ'\\\\\"|<[^<\"\\\\'\"'\"'(])'\nSEP='([;&|`]|[<>]?\\(|\\\\n)'\nCF='\"command\"[[:space:]]*:[[:space:]]*\"'\nREACH=\"($UNIT*$SEP)?\"\nPRE='[[:space:]]*((env|exec|xargs|sudo|time|do|then|else|if|elif|while|until)[[:space:]]+)*([^[:space:]\"\\\\;&|()`]*/)?'\nARG=\"([^$P]|'[^']*'|$DQ\"'\\\\\")+'\nARGS=\"([[:space:]]+$ARG)*[[:space:]]+\"\nT='(\\\\\"|'\"'\"')?'\"$DIR([/$P]|\\$)\"\nD='(\\\\\"|'\"'\"')?'\"$DIR(/[^$P]*)?\"'(\\\\\"|'\"'\"')?[[:space:]]*([;&|()<>`\"'\"'\"']|\\\\|$)'\nPAT=\"$CF$REACH$PRE((tee|mkdir|touch|truncate)$ARGS$T|(cp|mv|ln|install|rsync)$ARGS$D|(cp|mv|ln|install)$ARGS(-t[[:space:]]*|--target-directory(=|[[:space:]]+))$T|dd${ARGS}of=$T)|$CF$UNIT*>[>|]?[[:space:]]*$T\"\nwhile IFS= read -r c; do\n if jq -cn --arg c \"$c\" '{tool_input:{command:$c}}' | grep -Eq -- \"$PAT\"; then echo \"DENY  $c\"; else echo \"allow $c\"; fi\ndone <<'LIST'\nmv /a/s /r/_lym/s\nmv /r/_lym/s /r/app/_lym/s\nmv \"/r/_lym/s\" \"/r/app/_lym/s\"\nmv '/r/_lym/s' '/r/app/_lym/s'\nmv /r/_lym/s \"/r/app/_lym/s\"\ncp /r/_lym/s \"$HOME/x\"\ncp /a/s /r/_lym/s 2>/dev/null\ncp /a/s /r/_lym/s 2>&1\ncp /a/s /r/_lym/s # note\ncp /a/s \"/r/_lym/my file\"\nmv /a/s /r/_lym/s && ls\nmv -vt /r/_lym a\ngit mv app/s /r/_lym/s\ngit -C /r mv app/s _lym/s\nmkdir -p /r/_lym/{a,b}\ncat /r/_lym/x | tee /tmp/y\ndd if=/r/_lym/x of=/tmp/y\ndd if=/a of=/r/_lym/x\ncat > /r/_lym/x <<EOF\nrm -rf /r/_lym\ntouch -r /r/_lym/x /tmp/y\necho hi &> /r/.lym/x\nLIST"), counted as a state-changing git command outside every repository the fork created, run in the command's starting directory — a fork must never run a state-mutating git command that may change a repository it did not create; way forward: inspect the target's working tree, HEAD, branches, tags and remotes for what the fork changed, undo it, and resume the run
```

producer: Code-Burler-Review
state: failed
anomaly: producer-hard-failure
history_entries: 8
trace_file: /home/knatte/Code/loomyard-LYMHUB/lym-dir-outside-anchor/.lym/logs/trace-20261217T111828Z-c96dc02e449c0459-252219.log

history:
- Preflight / done / 2026-12-17T10:58:06Z
- Record-Write / done / 2026-12-17T10:58:08Z
- Drift-Baseline / skipped / 2026-12-17T10:58:11Z
- Drift-Await / skipped / 2026-12-17T10:58:14Z
- Drift-Expect / skipped / 2026-12-17T10:58:18Z
- Darn-Write / done / 2026-12-17T11:17:59Z
- Drift-Verify / skipped / 2026-12-17T11:18:02Z
- Code-Bouncer / stuck / 2026-12-17T11:18:27Z / routed to Code-Burler-Review
