# Decide the tent grant design after the tool-cache study

`tent-grants-by-c0d30c-decisions` · Note · sketch

Decision record: [Sketch](decision-tent-grants-by-c0d30c-decisions.md)

Depends on: [`tenter-bump-v0-12-0`](design-tenter-bump-v0-12-0.md), [`budget-findings-halt-landing`](design-budget-findings-halt-landing.md)

## Source

The study `docs/research/tent-grants-by-tool-query.md` asks whether every tented agent can run on three kinds of access:
a fixed read of the system directories, writes in the worktree and tenter's private `/tmp` and home alone,
and a read-only grant on each tool's package cache at the path the tool names.
Its verdict is plausible with named changes.
It is the input to a solid `motif` Discussion that looks for holes in it.

## Findings that ask for a decision

1. **Require tenter v0.12.0.**
   lym pins v0.11.0, which refuses the `private` section.
   The policy test holds lym's policy to tenter's copy, so the pin brings that copy's changes with it.
2. **Where a nested start writes.**
   A gate call from a tented agent is a nested start, which gets no private place:
   under tenter v0.12.0's policy copy it has no writable temporary directory, and a nested `dotnet` cannot bind its pipe.
   Keep `${tmpdir}`, start such a gate call from the host, or change tenter.
3. **Ask the tool, or grant its default path.**
   On Neve every answer is the default.
   A queried path is a placeholder the operator never sees, and a worktree's own config can steer npm, uv and NuGet,
   so lym would have to ask outside the worktree and check the answer.
4. **Whether kind 2 is strict.**
   Strict removes the agent Go caches: every start compiles cold and unpacks its modules into a tmpfs with no size limit.
5. **Kind 3 for uv and npm.**
   Neither reads a read-only cache and writes elsewhere.
   Either lym builds a dependency directory from the lock, as a farm run gets, or each start downloads.
6. **A fourth kind for toolchains in the home.**
   uv's CPython and fnm's Node lie in the home, and `node` is on `PATH` through `/run`.
   Neither is reachable in a tent today.
7. **The read on `/etc`.**
   Keep it whole, leave named entries out with `except`, or grant a list of what a tent needs after a walk.
8. **Remove the `gitconfig` and `git-user-config` grants.**
   Both can hold a credential, and a tented session's commits run on the host.
9. **Proxy budgets for downloads**, and whether a credentialed feed gets a trusted route per hub.
10. **Refuse a start without the `namespaces` layer**, where no private place is made.
