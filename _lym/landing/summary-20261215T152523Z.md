# Tent: drop the records store's write grants and probe them at a start

A tented session's commits and pulls of the records store now reach the host through the strand broker,
so the agent policy no longer grants a tent any write on the records store's `objects`, `refs` or `logs`.
Both stores are now read-only to a tent in the same way, and a tented start is refused while its policy still writes either.

## What changes

- `internal/tenting/agentpolicy/grants.yaml` drops the grants `bolt-git-objects`, `bolt-git-refs` and `bolt-git-logs`.
  Bolt's common dir keeps its read grant, and the records worktree's own admin dir stays writable, so its index and HEAD stay the session's.
  The header no longer lists every ref and object of Bolt's common dir among what a session can still reach.
- `go.mod` pins tenter to `v0.7.1-0.20261215110401-37bce16a5b99`, the commit whose `cli/testdata/lym-agent/grants.yaml` drops the same three grants,
  so `TestAgentPolicy_MatchesTenterLymAgentTestData` holds the two copies equal.
- `tentGuards` in `internal/shuttleengine/tenterreach.go` adds the records store's `objects`, `refs` and `logs`,
  read from Bolt's git data, to the paths a check start probes, as git writes.
  A start whose tent could write one is refused, naming the shipped agent policy's copy over the hub's `_tenter/grants.yaml`
  and its approval as the way forward, as for the code store.
- `TestAgentPolicy_GrantsNoWriteOnTheCodeStore` becomes `TestAgentPolicy_GrantsNoWriteOnEitherStore` and checks both common dirs.
  `TestAgentPolicy_ATaskSessionWritesItsIndexAndNoRefOfEitherStore` runs a tented `git update-ref` in the records worktree too,
  and expects it to fail with no branch made.
  `TestTentReach` gains a code run under a policy that writes the records store's refs, which is refused.
- `pattern/PATTERN-tent-git-writes.md`, its `PATTERN.md` entry and the `shuttleengine` package doc state the rule for both stores.

## Design decisions

- The records store's write dirs join the guard's git writes, not its plain guarded paths,
  so a hub whose approved policy predates this change gets the outdated-policy way forward, which names the shipped file to copy.
- The tenter pin is a pseudo-version of tenter's main; moving it to a tagged release is left to a later change.

## To check by hand

- On a hub whose approved `_tenter/grants.yaml` still holds the three grants, a tented launch is refused naming the records store's paths.
  Copy the shipped policy, approve it with `lym tenter approve`, and check that a tented session's board and records commits still land through the broker.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
