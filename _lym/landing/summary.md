# Tent: drop the records store's git write grants

A tented session no longer holds write access to the records store's `objects`, `refs` and `logs`.
The writes a tent makes to the records store that the strand broker carries, the own pair's records and the hub's Bolt checkout, no longer need the grants.
Every other in-process write to the records store is now refused inside a tent.
The grants also let a session move or forge a branch of any worktree of Bolt's repository.

## What changes

- `internal/tenting/agentpolicy/grants.yaml` drops `bolt-git-objects`, `bolt-git-refs` and `bolt-git-logs`.
  Bolt's common dir stays readable, and the records worktree's own admin dir stays writable, so its index and HEAD remain the session's.
  The header comment loses the line that listed Bolt's refs and objects among what a session can still reach.
- The start check in `internal/shuttleengine/tenterreach.go` probes the records store's `objects`, `refs` and `logs` for writes.
  It does so in every checkout the guard reads, where it used to probe only the linked worktree's code store.
  A start whose policy still writes one is refused with the existing way forward:
  copy the shipped agent policy over the start's grants file and run `lym tenter approve`.
  `codeStoreWriteDirs` becomes `storeWriteDirs`, and the guard's doc comments and `doc.go` follow.
- `go.mod` and `go.sum` move tenter to `v0.7.1-0.20261215110401-37bce16a5b99`.
  The pin is meant to be a tenter commit whose `cli/testdata/lym-agent/grants.yaml` also lacks the three grants,
  so that `TestAgentPolicy_MatchesTenterLymAgentTestData` finds both copies equal.
  Nothing in the tenter repository is edited here.
- `PATTERN.md` and `pattern/PATTERN-tent-git-writes.md` state that the tent holds no write grant on either store,
  and that a verb's in-process write to another records worktree is refused inside a tent.

## Tests

- `TestAgentPolicy_GrantsNoWriteOnEitherStore` checks the code store's and the records store's common dirs.
- `TestAgentPolicy_ATaskSessionWritesItsIndexAndNoRefOfEitherStore` runs the real git under the shipped policy
  and expects `update-ref` to fail in both the code store and the records store.
- `TestTentReach` gains a code run in a hub with a Bolt checkout whose policy writes the records store's refs, which is refused.
- `TestRunner_StartsSessionsInTenter` expects the three records store paths among the start's write probes.

## Design decisions

- The tenter pin is an untagged pseudo-version of tenter commit `37bce16a5b99`, taken ahead of a release.
  A tagged release replaces it later.
- The guard's prime-checkout exemption now applies only to the worktree root.
  Any other checkout, Bolt's included, adds its common dir's three directories to the git writes.

## To check by hand

- The `go.mod` pin of tenter is an untagged pseudo-version, `v0.7.1-0.20261215110401-37bce16a5b99`, not a release.
  Check that a tagged release replaces it before a build that must be reproducible from tags.
- Check that inside a tent the verbs that write a records worktree other than the session's own pair, or a Bolt checkout
  other than the hub's own, still behave as the pattern now says: their in-process writes are refused.
  No test here runs such a verb in a tent.
- `TestAgentPolicy_MatchesTenterLymAgentTestData` was not run against the new pin: run it to confirm the parity.
- The full test run was not repeated by hand against a real tented session on a kernel that enforces grants;
  the real-git test above skips where tenter does not enforce.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
