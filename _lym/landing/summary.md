# Make the code store read-only in the tent and refuse older policies

A tented session's `add`, `commit` and ref-moving `reset` on the code store already go through lym's git shim
and the strand broker to the host, and lym's merge and report-head reset steps run there as gated runs.
This change drops the tent's write grants on the code store, so the real git called past the shim cannot write it.
It also refuses a tented start that can still write the store.

A new `PATTERN-tent-git-writes` states the rules for a tent's code-store git.
`PATTERN-strand-broker` gains a section on the git request: its closed set of operations,
the caller text it carries, and the `fabric-merge` kind's step and paths.
Its line in `PATTERN.md` now covers code-store git.

## What changes

**The shipped agent policy.**
`internal/tenting/agentpolicy/grants.yaml` drops the `git-objects`, `git-refs` and `git-logs` grants.
A linked worktree's own admin dir stays writable, so its index and HEAD stay the session's.
`go.mod` moves tenter from v0.5.1 to v0.6.0, whose `cli/testdata/lym-agent/grants.yaml` holds the same policy.

**The start check.**
Before each tented launch, revival and code run, `tentGuards` now also probes these paths for writing:

- the code store's `objects`, `refs` and `logs`, for a linked worktree;
- the git shim root;
- the root of the host git policies, under `tenter-git` in lym's per-user state directory.

A tent that can write one runs on an approved policy older than the shipped one, and the start is refused.
The way forward, from a host shell, is to copy `internal/tenting/agentpolicy/grants.yaml`,
at the commit the running lym was built from, over the start's grants file (`_tenter/grants.yaml` in a hub),
then run `lym tenter approve`.

**The prime.**
A tented launch or revival in the prime is refused.
There the checkout's git dir is the code store's common dir, which the policy's `git-dir` grant writes,
so approving a new policy clears nothing.
The refusal names the host shell, or `shuttle.tenting` off, as the way forward,
also when tenter's check start fails for another reason.

## Design decisions

- **A missing Landlock layer lifts both new refusals.**
  Without it no grant decides what a start writes.
  A host that lacks only another layer, such as `namespaces`, still enforces the grants and is still refused.
  A host without Landlock can still be refused by the existing check on lym's per-user state directory,
  so this change does not make such a host start tented sessions.
- **A code run in the prime is not refused as such,** since a gate's tier commands there start no session.
  The probes of the shim root and the host git policies' root still apply to it.
- **The two roots are probed whole,** so a grant reaching another binary's shim directory
  or another hub's host git policy refuses too.
- **The records store stays writable.**
  The policy still grants writes on the `objects`, `refs` and `logs` of Bolt's common dir,
  because lym's own records verbs write that store from inside a tent.

## Tests

- `TestAgentPolicy_GrantsNoWriteOnTheCodeStore`: the shipped policy grants no write on the code store's
  `objects`, `refs` or `logs`, and grants the git shim directory read and exec only.
- `TestAgentPolicy_ATaskSessionWritesItsIndexAndNoRefOfTheCodeStore`: under the shipped policy,
  the real git in a tented start fails to write a ref of the code store and writes the worktree's own index.
- New `TestTentReach` rows: a tent that can write the code store's refs, the git shim root
  or the host git policies' root is refused, as is a start in the prime,
  and the two new refusals stand down where Landlock is not enforced.

## To do by hand

- Every hub with `shuttle.tenting` on refuses its tented starts in linked worktrees after this lands,
  until the operator copies the new policy into `_tenter/` and runs `lym tenter approve` from a host shell.
- Such a hub can no longer run a tented session in its prime.
  Do the prime's work from a host shell, or turn `shuttle.tenting` off.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
