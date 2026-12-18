# Bump tenter to v0.13.0: private /tmp and home per start

## What changes

`github.com/Knatte18/tenter` goes from v0.11.0 to v0.13.0, with `go.sum`.
Each tent start now gets a private `/tmp` and a private home, each an empty tmpfs that holds only what the grants and `read_only` entries name beneath it.
The lym-agent fixture reads `~/.nuget/packages` read-only and no longer reads the host's `NuGet.Config`.
NuGet's config and http-cache live in the private home.

v0.13.0 rather than v0.12.0, because v0.12.0 alone breaks a nested start:
v0.13.0 gives a nested start with a private tmp its own temp dir under the outer private `/tmp`, with `TMPDIR` set to it.

### Agent policy (`internal/tenting/agentpolicy/grants.yaml`)

- Adds a `private:` section: `tmp` with read, write, exec and connect, and `home` with read, write and exec.
  The `tmp` connect keeps the creel and farm sockets under `${lym_temp}` reachable.
- Adds a read-only `nuget-packages` grant on `~/.nuget/packages`.
- Drops the `tmpdir` placeholder and its grant, and `TMPDIR` from `env.keep`.
- Documents that a start of this policy without the namespaces layer has no writable temp dir.
  A nested tenter killed with SIGKILL leaves its temp dir in place.

### Code

- `internal/tenting` no longer creates a per-session temp directory.
  `PlaceholderTmpdir`, `Confinement.TempDir`, `startTempDir` and the `TMPDIR` assignment in `Line` and `Argv` are removed.
  `TMPDIR` also leaves `agentPolicyEnvNames` in `internal/sandboxhub`.
- A start made inside a tent fills `login_file` with a new empty file in place of the real login, and the nested start reads no login.
  The file is made with `os.CreateTemp` in the process's temp dir, not under lym's temp root,
  since tenter refuses a start whose grants reach a login file and the agent policy grants that root.
  `cmd/lym/baretemp_test.go` admits this one creation call on its allowlist, with the reason.
- A policy that still declares the `tmpdir` placeholder is refused as an older policy, with the way forward for an outdated agent policy.
- The agent-policy hub test and `TestConfinement_Line`, `TestConfinement_Argv` and `TestForAgent` follow the removals.
  `TestAgentPolicy_MatchesTenterLymAgentTestData` now also compares the `private` section against tenter's copy.
- Doc comments in `internal/shuttleengine`, `docs/` and `pattern/PATTERN-lym-files.md` follow the change.

## Design decisions

- No lym-side temp directory remains for a session: its programs use the private `/tmp`, and `go test` and `go run` run their binaries from it.
  This is what makes the earlier `${tmpdir}` grant needless.
- The login stand-in lies outside lym's temp root on purpose, as above.
- A policy with `tmpdir` fails loudly rather than starting with an unfilled placeholder.
- The door is one-way: the agent policy is installed and approved on a host, outside the repository.
  A reverted binary would read the policy the new binary's operators installed, so a revert does not undo its effect.

## To check by hand

- That a revert of this commit leaves an installed agent policy working, or refused with a clear way forward.
  The door below is one-way because the policy an operator has installed outlives the revert.
- That the error for a policy still declaring `tmpdir`, raised in `forAgent` in `internal/tenting/tenting.go`,
  names a way forward an operator can follow.
- A tented session on a host without the namespaces layer, and a .NET restore from `~/.nuget/packages`.
  Neither is exercised by the changed tests.

## Merge danger

**Door:** one-way
**Blast radius:** tenting
