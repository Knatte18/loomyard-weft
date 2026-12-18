Fixed `cmd/lym.TestGitrepoBoundary_PinnedRunCallSites`:
`resolvePushDestination` now reads the push URL through `gitexec.RemoteURL` and calls no runner,
so I removed its stale entry from the pinned list.
No product code changed.

`lym gate test --gate darn-write` passed afterwards.
No failure is left.
