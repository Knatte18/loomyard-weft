# Build test lym binaries without VCS stamping

Tests that build `./cmd/lym` through `internal/testkit/lymbin` now pass `-buildvcs=false` to `go build`.

With the default `-buildvcs=auto`, a build from a module root inside a git checkout stamps VCS information and starts git about four times to read it.
The test cost counter counts each of those git starts as a git call and as a process.
So the same package cost 20 processes and 12 git calls on a host whose test tree is a git checkout, against 8 and 0 on a host where the starts went uncounted.
One recorded per-package baseline could not fit both, and every run on the other host failed its budget.
With no stamping, a build starts no git, and the package's counts are the same on every host.

The existing build test now also asserts that the built binary's build info holds no `vcs` setting.
That assertion fails without the fix only on a host whose module root is a git checkout:
elsewhere go stamps nothing either way, and the build always runs from the module root the test binary starts in.

## Design decisions

- The flag sits in lymbin's one build call, not in the environment of every test run:
  it changes only the binaries the tests build, and leaves stamping of release builds alone.
- No test relies on a lymbin-built binary carrying VCS information.
- The package's raised cost baseline was reopened so the landing records the lower counts the hosts now share.

## Merge danger

**Door:** two-way
**Blast radius:** testkit
