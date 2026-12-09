Fixed: `internal/gitexec` tier1 ran out its 20-minute timeout.

`TestRun_RemoteBounds` runs git against `ext::<script>` remotes, and `hostwait.HostOf` read `ext::...` as the scp-like host `ext`.
The first timed-out or stalled row started a 2-minute machine-wide wait on `ext`, and later rows slept through it, with the waits doubling.
`HostOf` now returns an empty host for a remote-helper address (`<helper>::<address>`), so such a call is never gated.
A `RemoteHelper` row was added to `TestHostOf`.
Commit: `fix: read a remote-helper address as reaching no host, so ext:: test remotes start no machine-wide wait`.

After the fix, `lym gate test --gate darn-write` passes in tier1 and tier0, and `lym loom lint-comments` is clean.
Nothing was left unfixed, and the worktree is clean.
