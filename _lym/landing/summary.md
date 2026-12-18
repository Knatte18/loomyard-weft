# Bump tenter to v0.13.0: private /tmp and home per start

`github.com/Knatte18/tenter` moves from v0.11.0 to v0.13.0.
With it, every tented start gets a private `/tmp` and a private home:
each is an empty tmpfs that holds only what the grants and `read_only` entries name beneath it.
A nested start, such as a test run a confined session asks for, gets a temp directory of its own under the outer start's `/tmp`,
which tenter names in `TMPDIR` and removes at the start's end.

The shipped agent policy, `internal/tenting/agentpolicy/grants.yaml`, follows tenter's lym-agent fixture at v0.13.0,
which a test holds it to:

- a `private` section turns on the private `/tmp` (read, write, exec, connect) and the private home (read, write, exec);
- a read-only grant on `~/.nuget/packages` lets a .NET restore read the host's packages.
  The host's `~/.nuget/NuGet/NuGet.Config`, which may hold feed credentials, is absent in the session,
  and NuGet keeps its own config and http-cache in the private home;
- the `tmpdir` placeholder, its read, write and exec grant, and `TMPDIR` in `env.keep` are gone.

The session temp directory that the policy's `tmpdir` placeholder needed is removed:
`tenting.PlaceholderTmpdir` and `Confinement.TempDir` are gone,
as is the code that reused a session's own `TMPDIR` for a start made inside a tent.
The pane line and argument list no longer set `TMPDIR`.
Inside a tent, the empty directory that stands in for the account's config directory now lies in the session directory
of the start's owner under lym's temp root, swept once that owner is gone, where it used to lie in the session's `TMPDIR`.
`internal/sandboxhub` drops `TMPDIR` from the variables a sandbox child keeps, matching the policy's `env.keep`.
`docs/overview.md`, `docs/tenter-network.md`, `pattern/PATTERN-lym-files.md` and the package docs say the same.

The bump goes to v0.13.0 rather than v0.12.0.
In v0.12.0 a nested start makes no private `/tmp`,
so test runs started from inside a confined session would have had no directory they could both write to and run programs from.

Not run here: the tests that start tenter itself, `TestAgentPolicy_MatchesTenterLymAgentTestData` and the hub tests
in `internal/tenting/agentpolicy_hub_linux_test.go`.
Without comments, the policy file is line for line the same as tenter's fixture.
A hub must copy the new policy into `_tenter/` and approve it again before its sessions get the private places.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
