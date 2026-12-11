# Refuse a session launch whose tent can write files run outside it

With `shuttle.tenting` on, the check start before each LLM session launch now also probes, from inside tenter,
whether the session's policy lets it write or redirect a file that is run or trusted outside every tent.
If it does, no session starts.
The error names each such path, the grants file to change and the `tenter approve` line.

This addresses paths 9, 12, 13 and 14 of `docs/research/llm-code-run-unconfined.md`.
Those are closed only when the tent's policy keeps the files read-only.
Agents never edit `_tenter/`, so the code checks the policy instead of writing it.

**After merging, where `shuttle.tenting` is on and `tenter` is found,
a policy that grants write access to any guarded path stops session launches until it is changed and approved.**

## What is guarded

- A Claude session's account: its plugin tree, `settings.json` and `.credentials.json`.
- A Codex session: the user's Claude plugin tree, whose session-start hooks its setup runs.
- The install directory of the running binary, which the daemons execute again.
- Bolt's `_lym/config/` and `.lym/config/`.
- The prebuilt binaries under Bolt's `.lym/gate/`, which other sessions' test runs execute.
- Git config and hooks of the worktree's repository and of the records store, which Bolt is a checkout of.
- `config.worktree` of the launching worktree and of every checkout of the records store.
  A missing one is probed only when `extensions.worktreeConfig` is on.

## Design decisions

- **The probe tests the filesystem and does not parse the policy.**
  A shell script run by `tenting.Confinement.Check` tries to create a file in each directory
  and to open each file for appending.
  It removes what it creates and writes nothing to existing files.
- **A missing path counts as writable** when its nearest existing directory is.
- **Symbolic links are followed to their target.**
  A link lying in a writable directory also counts, since the session could replace it.
  Such a link cannot be made read-only: narrow the grant over its directory, or replace the link with what it names.
- **A mode bit is not protection.**
  For a path the user owns, the probe adds the missing owner permission, retries and restores the mode.
  Probing checks take a lock in the user's temp root so that none reads a mode another has changed.
- **Engines name their own account files** in `Launch.GuardedPaths`.
  The run record keeps them as `guardedPaths`.
- **A restart into tenter is probed before anything is stopped.**
  A failure leaves the session running.
  A waiting run sends a notice; the idle watcher in `internal/orchengine` only logs the failure.
  The probe uses the recorded `guardedPaths`,
  so an account the worktree has switched to since the last launch is first probed at the relaunch itself,
  as is the account of a record that holds none.

## To check by hand

- **Write grants beneath a guarded directory are not detected**
  (`probeScript` and `Confinement.Check` in `internal/tenting/tenting.go`).
  A directory is probed at its own path only,
  so a grant on one plugin's install directory or on `hooks/pre-commit` lets the launch through.
  This is a known limit, also stated in the `internal/shuttleengine` package doc and the research doc.
  Check the hub's policy for such grants.
- **Try a launch under a real tenter with the hub's policy.**
  The probe test in `internal/tenting/probe_test.go` runs the script outside tenter.
  Confirm that the intended policy is accepted and that a write grant on a guarded path is refused.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
