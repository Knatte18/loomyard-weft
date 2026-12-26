The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/tackler-detached-chain-head/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/shedarbiter.TestCall_Edits/a_resume_after_a_commit_on_a_detached_HEAD_hands_on:
internal/shedarbiter/call_test.go:1280: attempt snapshot = &{Head:aaa Branch: Dirty:map[]}; want the worktree at spawn, {Head:aaa Branch:task Dirty:map[]}
internal/shedarbiter/call_test.go:1288: IsAncestor(sha, ref) = ["" ""]; want the spawn HEAD and the current HEAD, ["aaa" "bbb"]
internal/shedarbiter/call_test.go:1291: CommitLog(from, to) = ["" ""]; want the spawn HEAD and the current HEAD, ["aaa" "bbb"]

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
