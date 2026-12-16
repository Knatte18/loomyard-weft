# Verify fix 3: blocked, nothing fixed

No code was changed and nothing was committed.
The one failure needs a commit in the tenter repository, which this worktree's session may not make.

## Left: `internal/tenting.TestAgentPolicy_MatchesTenterLymAgentTestData`

**Cause.**
Card 9 (`b9958e8f9`) added the read-only grant `lym-state-peers` to `internal/tenting/agentpolicy/grants.yaml`, as the plan says.
The test requires that policy to equal `cli/testdata/lym-agent/grants.yaml` at the tenter version `go.mod` pins, `v0.7.1-0.20261215110401-37bce16a5b99`.
That file lacks the grant.
Besides comments, the grant is the only difference between the two files.

**Why it is not fixed here.**

- The grant is intended: the plan's "Tented gate calls" decision and card 9 call for it, so removing it is wrong.
- The test is right: `pattern/PATTERN-tent-git-writes.md`, "The grants", requires the two policies to be equal,
  so excepting the grant would weaken the test and break that entry.
- No tenter version to move to has the grant.
  It is missing from the remote main at `a6e0669`, and a search of every ref in the local tenter clone finds it in no commit.

**Way forward, for the parent or the operator.**

1. In the tenter repository, add this under `grants` in `cli/testdata/lym-agent/grants.yaml`, then commit and push:

   ```yaml
   # The peer record and its lock, which a tented gate call reads to choose its farm peer.
   # The record holds no key; the keys stay in lym-credentials, which stays unread.
   lym-state-peers:
     kind: path
     path: ~/.local/state/lym/peers
     access: [read]
   ```

2. In this worktree, move the tenter version in `go.mod` and `go.sum` to that commit.

**Choose the base of the tenter commit with care.**
Tenter's main has moved past the pinned commit: `dfd1564` changes the same file's login handling.
It adds a `login_file` placeholder, drops the `account-login` entry and changes the anthropic route.

- A commit on a branch from `37bce16` that adds only the grant clears this failure with no other policy change.
  This is the one I recommend.
- A commit on tenter's main also needs the new login handling taken into the shipped policy and into the code that fills its placeholders, which is outside this plan.

Running the verify again before the version moves fails the same way.
