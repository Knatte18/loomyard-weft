# Refuse a tent that can write the code store, and tented prime sessions

A tented session's code-store git now goes through lym's git shim and the strand broker, so the tent no longer needs to write the code store's `objects`, `refs` or `logs`.
This change makes the tent check catch a hub whose approved agent policy still lets it,
and states the whole set of rules for a tent's code-store git in a new `PATTERN-tent-git-writes`.

## What changes

The tent check that runs before each tented launch, revival and code run (`tentGuards` in `internal/shuttleengine/tenterreach.go`)
now also probes these paths for writing:

- the code store's `objects`, `refs` and `logs`, for a linked worktree;
- the git shim root, which holds every lym binary's `git` script;
- the root of the host git policies, under `tenter-git` in lym's per-user state directory.

Only the host writes these for a tented session.
A tent that can write one runs on an approved policy older than the shipped agent policy,
so the start is refused with its own way forward:
from a host shell, copy `internal/tenting/agentpolicy/grants.yaml` to the hub's `_tenter/grants.yaml` and approve it with `lym tenter approve`.

A tented launch or revival in the prime is refused whatever the probes find.
There the checkout's git dir is the code store's common dir, and the policy's grant on a checkout's git dir writes it, so re-approving clears nothing.
The refusal names the host shell, or `shuttle.tenting` off, as the way forward.

Where tenter reports its landlock layer not enforced, neither refusal applies.

`tenting` gains `HostGitConfigRoot`, `Confinement.OutdatedAgentPolicyWayForward` and `Check.LandlockMissing`.

## Design decisions

- **The landlock layer alone decides "not enforced".**
  On a host without Landlock no grant decides what a start writes, so the probes and the prime refusal stand down there.
  A host that lacks another layer, such as `namespaces` on a kernel that restricts user namespaces, still enforces the grants,
  so both refusals still apply there.
- **A code run in the prime is not refused.**
  Only a session's launch and revival refuse the prime; a gate's tier commands there start no session.
  The probes of the shim root and the host git policies still apply to it.
- **The two roots are probed whole.**
  The git shim root and the host git policies' root are probed rather than one binary's shim directory or one hub's policy directory,
  so a grant reaching another binary's or another hub's directory refuses too.
  Both already lie under lym's per-user state directory, which the check probes;
  naming them gives such a grant its own way forward.
- **The agent policy's grant change and the tenter bump are not in this change yet.**
  Dropping the `git-objects`, `git-refs` and `git-logs` grants must land with a bump to tenter v0.6.0, whose test data holds the same policy.
  tenter v0.6.0's test data also holds the `hub_dir` grant that a separate change brings with tenter v0.5.1,
  so this branch takes the bump after that change lands, and takes none of it before.
  Until then the shipped policy keeps those grants, and the new probes refuse a tent under it in a linked worktree.
- `PATTERN-strand-broker` gains a section on the git request, and its overview line now covers code-store git.
- A follow-up records the records store's remaining gap:
  the policy still grants writes on Bolt's common dir's `objects`, `refs` and `logs`, since lym's own records verbs write that store from inside a tent.

## Tests

`TestTentReach` in `internal/shuttleengine/tenterreach_test.go` gains rows for:

- a launch, a replay and a code run that can write the code store's refs, the git shim root or the host git policies' root, each refused with the shipped policy, `_tenter/grants.yaml` and `lym tenter approve` named;
- a launch and a replay in the prime refused, naming the common dir, the host shell and `shuttle.tenting` off, with `namespaces` not enforced as well;
- a start that goes on: one that can write the refs without landlock, a replay in the prime without landlock, a code run in the prime and a launch in a linked worktree.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
