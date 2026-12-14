---
round: 2
focus:
  - "In internal/tenting/agentpolicy/grants.yaml: does any grant still give write at or under ${git_common_dir}/objects, refs or logs (grants git-objects, git-refs, git-logs), is git-shim-dir exactly [read, exec], and do the file's header and the comment above git-common-dir describe what the grants now allow?"
  - "go.mod and go.sum: is github.com/Knatte18/tenter at v0.6.0 on top of a merge of main (read the merge through git show --remerge-diff), and does TestAgentPolicy_MatchesTenterLymAgentTestData in internal/tenting/agentpolicy_test.go match that version's testdata?"
  - "Do tier-1 tests exist that (a) parse the shipped policy and fail when a code-store write grant returns, and (b) start a tented process in a linked worktree, fail to update a code-store ref with the real git and succeed in writing the worktree's own index? Does the Held by line in the section The grants of pattern/PATTERN-tent-git-writes.md name the tests that hold the rule?"
  - "With the grants as shipped, can a tented launch, revival and code run in a linked worktree start, and are the statements about code-store writes in PATTERN-tent-git-writes, PATTERN-strand-broker, internal/shuttleengine/doc.go and the outdated-policy refusal true?"
  - "internal/shuttleengine/tenter.go checkStart: for a launch in the prime, what does the operator read when tenter's check start returns ErrRefused or another error, and does D9's prime refusal with its way forward reach them then?"
  - "internal/shuttleengine/tenter.go checkStart and tentGuards in tenterreach.go, on a host without Landlock: what does a real report list for userStateDir, the shim root and the host git root, which refusal results, and do the TestTentReach no-landlock rows and their comments say what they actually pin?"
  - "internal/tenting/tenting.go OutdatedAgentPolicyWayForward with an empty ConfigDir, a start outside a hub: does every place the text names exist for that start?"
  - "internal/shuttleengine/tenterreach.go tentGuards: can a tented start take a worktree root below its checkout, for example through NewDetachedRunner, and if so do the code-store probes and the prime refusal still apply?"
---
