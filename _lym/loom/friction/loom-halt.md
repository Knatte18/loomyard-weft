loom halted failed at Code-Burler-Review

```
shedadapters: Code-Burler-Review (burler-review): round 1 attempt 1: review: burler: fork "/home/knatte/.claude-account2/projects/-home-knatte-Code-loomyard-LYMHUB-secret-files-in-code-commits/331b50ad-c9bd-4d7d-b479-8758e70699bc/subagents/agent-ab8b66be54074c58c.jsonl" ran a git-mutating command ("d=.scratch/gitcheck-code-correctness; git init -q -b main $d; git -C $d config user.email a@b; git -C $d config user.name t; echo a > $d/a; echo r > $d/root.pem; git -C $d add .; git -C $d commit -qm root; git -C $d switch -qc side; echo s > $d/side.pem; echo two > $d/z.txt; printf y > $d/$'\\nlead'; git -C $d add .; git -C $d commit -qm side; git -C $d switch -q main; echo b > $d/b; git -C $d add .; git -C $d commit -qm b; git -C $d merge -q --no-ff --no-commit side; echo e > $d/evil.pem; git -C $d add .; git -C $d commit -qm merge; ln -s a $d/link; git -C $d add .; git -C $d commit -qm link; ln -sf b $d/a; git -C $d add .; git -C $d commit -qm typechange; git -C $d mv b moved.pem; git -C $d commit -qm rename; git -C $d commit -q --allow-empty -m empty; echo HEAD | git -C $d log --no-show-signature --root --no-renames --diff-merges=combined --diff-filter=A --name-only -z --format=/%H --stdin --not '--glob=refs/remotes/origin/*' | cat -A; echo; git -C $d log --oneline | cat; echo c1 > $d/c1; git -C $d add .; git -C $d commit -qm c1; git clone -q --bare $d .scratch/gitcheck-code-correctness-2; git -C $d push .scratch/../../gitcheck-code-correctness-2 HEAD~1:refs/heads/main 2>&1 | cat; ls -d .scratch/gitcheck-code-correctness*"), counted as a push after ln, since a link may lead out of every repository the fork created — a fork must never run a state-mutating git command that may change a repository it did not create; no target change was found: the audit found no write or edit call and no state-changing git command outside a repository a fork created, and the push from .scratch/gitcheck-code-correctness went to a destination the audit could not place; way forward: check that destination is neither the target's repository nor one of its remotes, and resume the run
```

producer: Code-Burler-Review
state: failed
anomaly: producer-hard-failure
history_entries: 8
trace_file: /home/knatte/Code/loomyard-LYMHUB/secret-files-in-code-commits/.lym/logs/trace-20261223T174514Z-d0046ef798e0d3be-3151128.log

history:
- Preflight / done / 2026-12-23T17:30:30Z
- Record-Write / done / 2026-12-23T17:30:33Z
- Drift-Baseline / skipped / 2026-12-23T17:30:35Z
- Drift-Await / skipped / 2026-12-23T17:30:38Z
- Drift-Expect / skipped / 2026-12-23T17:30:40Z
- Darn-Write / done / 2026-12-23T17:44:42Z
- Drift-Verify / skipped / 2026-12-23T17:44:45Z
- Code-Bouncer / stuck / 2026-12-23T17:45:12Z / routed to Code-Burler-Review
