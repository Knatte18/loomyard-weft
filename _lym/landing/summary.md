# Refuse a tented start without an approved host git policy

With `shuttle.tenting` on, a session's commits run on the host under the hub's host git policy,
which lives in a directory per hub under `tenter-git` in the per-user state directory.
Nothing checked that policy before a session started.
On a hub where it was missing or not approved, a writer did all its work and was refused only at its first commit.

A launch, a revival and a restart into tenter in a hub now check that policy before any session starts.
The refusal is `tenting.HostGitRefusal`:
it names the directory, the shipped policy to copy into it and the `lym tenter approve` line to run.
`lym` still installs and approves no policy itself.

## What changes

- `fabricengine.CheckHostGit` makes the check that every host git operation makes first, and runs no git.
  `OpenHostGit` and `CheckHostGit` share one body, so a start and a commit judge the policy the same way.
- `shuttleengine` calls it after the existing check start of tenter.
  A refused restart leaves the running session as it is, as for the other refusals.
- `PATTERN-tent-git-writes`, `docs/overview.md`, the package docs
  and the status of the study `docs/research/area-trial-sandboxes-round-3.md` describe the new refusal.

## Design decisions

- **The start is refused, not the switch.** Turning `shuttle.tenting` on is still accepted without a host git policy.
- **A code run is not checked.** It starts no session.
- **`lym claude run` is not checked.** The operator's own session has no pane identity record,
  so the host refuses its git whatever the policy says, and it commits from a host shell.
- **A start made inside a tent is not checked**, since the outer start passed the check.
- **A worktree root with no git checkout is not checked.** No host git runs for it.
- **One more tenter start.** Each tented launch or revival in a hub makes one further check start.

## Not covered

- An approved policy can still be refused at a commit, for a layer present at the approval and missing at the commit.
  The start is checked from the launching process, which can see other layers than the process that runs the commit.
  The trial study records a commit on `sbone` refused again after the approval.
- The loop that re-prompts a writer whose commit is refused is unchanged.

## Tests

- `TestRunner_StartsSessionsInTenter` gains a hub with no host git policy and a hub whose policy is not approved.
  Each refuses the launch, starts no session, and names the directory and the approve line.
- `TestRevivalLine` gains a hub with no host git policy, where nothing is replayed.
- `TestHostGit_RunsEachOperationOnTheOwnBranchUnderThePolicy` holds `CheckHostGit` against a real tenter,
  with the policy missing, not approved and approved.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
