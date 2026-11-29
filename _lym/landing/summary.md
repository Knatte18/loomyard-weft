# Test git allows only the file transport, widened per repository

The hermetic test git environment set `GIT_ALLOW_PROTOCOL=file:ext:http` process-wide.
The `ext::` tests and the tests whose origin is a refused loopback port at `http://127.0.0.1:1` needed it,
but it also let any test git command connect to a plain `http://` origin on any host.

## What changes

- `gitkit.HermeticGitEnv` writes `protocol.allow = never` and `protocol.file.allow = always` into the neutral global config,
  so every test git uses the file transport alone unless a test widens it.
  It unsets `GIT_ALLOW_PROTOCOL`: a value inherited from the operator's shell would override every `protocol.<name>.allow` key.
- New `gitkit.AllowHTTPTransport(tb, dir)` sets `protocol.http.allow = always` in the repository holding `dir`.
  Each loopback-http test calls it on the repository whose origin it points at `http://127.0.0.1:1`,
  so git still reports `connection refused`, which `gitexec.IsTransportFailure` classifies as a transport failure.
  The key goes into the repository's shared config, so the pair and records worktrees of that repository see it too.
- Two tests that list or push to the loopback URL directly widen it themselves:
  `provokedTransportError` in `internal/fabricengine` passes `-c protocol.http.allow=always`,
  and `TestIsTransportFailure_RealGit` sets the key in its scratch repository.
- The `ext::` tests already set `protocol.ext.allow` in their repository or with `git -c`, so they need no change.
- `TestHermeticGitEnv_AllowsOnlyTheFileTransportAndNoPrompts` replaces `TestHermeticGitEnv_RefusesHostedOriginsAndPrompts`.
  It asserts that `GIT_ALLOW_PROTOCOL` is unset, that git refuses `https` and plain `http` before connecting,
  and that a repository widened by `AllowHTTPTransport` reaches the refused port.
  On the old code the `http` row fails, because git connects instead of refusing the transport.
- The gitkit package doc and `PATTERN-test-isolation` now say the environment allows only the file transport,
  and they say how a test widens it for its own git.

## Design decisions

- The tests widen the list per repository through git config, not per command through the environment.
  The loopback tests point a repository's origin at the port and then run production code that spawns git through `gitexec`.
  `gitexec` copies `os.Environ()`, and parallel tests rule out `t.Setenv`.
  A per-command environment seam would therefore need a test-only hook in production code.
  Setting `protocol.<name>.allow` in that repository's config reaches every git the production code runs there, and production code stays untouched.
  This only works now that `GIT_ALLOW_PROTOCOL` is unset, since that variable overrides the config keys.
- The `ext::` tests keep their existing per-repository or `git -c` opt-in, which is the same mechanism.

## Merge danger

**Door:** two-way
**Blast radius:** tests
