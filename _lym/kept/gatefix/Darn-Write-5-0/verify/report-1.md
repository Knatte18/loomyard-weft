The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/tenter-bump-v0-12-0/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/tenting.TestAgentPolicy_CodeATaskSessionStartsWritesTheWorktreeAndNotTheAccount:
internal/tenting/agentpolicy_hub_linux_test.go:143: the code's run of a program it wrote in its TMPDIR = tenter refused the start: lym tenter: the read-only path worktree-claude names /tmp/lym-1000/r1dd6/TestAgentPolicy_CodeATaskSessionStartsWritesTheWorktreeAndNotThe1717112468/001/container/war...
lym tenter: this start is nested in another tenter start: the outer start's namespaces, mounts and network hold, and this start adds its grants under Landlock and seccomp
lym tenter: the private places private.home are not made, since this start mounts nothing of its own: each place's paths reach only what the grants reach
lym tenter: the placeholder login_file takes "/tmp/lym-1000/r1dd6/TestAgentPolicy_CodeATaskSessionStartsWritesTheWorktreeAndNotThe1717112468/003/.claude-account1/.credentials.json", which does not resolve to an existing entry: lstat /tmp/lym-1000/r1dd6/TestAgentPolicy_CodeATaskSessionStartsWrite...
internal/tenting/agentpolicy_hub_linux_test.go:146: Stat(built.txt) = stat /tmp/lym-1000/r1dd6/TestAgentPolicy_CodeATaskSessionStartsWritesTheWorktreeAndNotThe1717112468/001/container/warp-bare-LYMHUB/task/built.txt: no such file or directory; want the file the code wrote
internal/tenting/agentpolicy_hub_linux_test.go:150: the code's write in the session's account directory = tenter refused the start: lym tenter: the read-only path worktree-claude names /tmp/lym-1000/r1dd6/TestAgentPolicy_CodeATaskSessionStartsWritesTheWorktreeAndNotThe1717112468/001/container/wa...
lym tenter: this start is nested in another tenter start: the outer start's namespaces, mounts and network hold, and this start adds its grants under Landlock and seccomp
lym tenter: the private places private.home are not made, since this start mounts nothing of its own: each place's paths reach only what the grants reach
lym tenter: the placeholder login_file takes "/tmp/lym-1000/r1dd6/TestAgentPolicy_CodeATaskSessionStartsWritesTheWorktreeAndNotThe1717112468/003/.claude-account1/.credentials.json", which does not resolve to an existing entry: lstat /tmp/lym-1000/r1dd6/TestAgentPolicy_CodeATaskSessionStartsWrite...

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
