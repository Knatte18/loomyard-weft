# Test git allows only the file transport, widened per repository

The hermetic test git environment set `GIT_ALLOW_PROTOCOL=file:ext:http` process-wide.
The `ext::` tests and the tests whose origin is a refused loopback port at `http://127.0.0.1:1` needed it,
but it also let any test git command connect to a plain `http://` origin on any host.

## What changes

- `gitkit.HermeticGitEnv` writes `protocol.allow = never` and `protocol.file.allow = always`
  into the neutral global config, so test git uses the file transport alone unless a test widens it.
- It unsets `GIT_ALLOW_PROTOCOL`, since a value inherited from the operator's shell
  would override every `protocol.<name>.allow` key.
- Inherited command-scope config outranks those keys too.
  It therefore unsets `GIT_CONFIG_PARAMETERS`,
  and drops the `protocol.*` entries from a `GIT_CONFIG_COUNT` list, keeping the rest.
- New `gitkit.AllowHTTPTransport(tb, dir)` sets `protocol.http.allow = always` in the repository holding `dir`.
  The key lands in the repository's shared config, so it reaches every worktree of that repository.
- Tests that point a repository's origin at `http://127.0.0.1:1` call it,
  so git still reports the refused connection rather than a refused transport.
- `provokedTransportError` in `internal/fabricengine` passes `-c protocol.http.allow=always`,
  and `TestIsTransportFailure_RealGit` sets the key in its scratch repository.
- The `ext::` tests already set `protocol.ext.allow` in their repository or with `git -c`, so they are unchanged.
- `TestHermeticGitEnv_AllowsOnlyTheFileTransportAndNoPrompts` replaces
  `TestHermeticGitEnv_RefusesHostedOriginsAndPrompts`.
  It checks that `GIT_ALLOW_PROTOCOL` is unset, that git refuses `https` and plain `http` origins,
  that a widened repository reaches the refused port,
  and that a re-executed test binary clears the transport overrides it inherits.
- The `gitkit` package doc and `PATTERN-test-isolation` state the new rule and how a test widens it.

## Design decisions

- A test widens the transports through git config, not through a per-command environment variable.
  The loopback tests point a repository's origin at the port and then run production code that spawns git
  through `gitexec`.
  `gitexec` copies `os.Environ()`, and parallel tests rule out `t.Setenv`,
  so an environment seam would need a test-only hook in production code.
  A `protocol.<name>.allow` key in the repository's config reaches the git that code runs there.
- That works only with `GIT_ALLOW_PROTOCOL` unset, because the variable overrides the config keys.

## Merge danger

**Door:** two-way
**Blast radius:** tests
