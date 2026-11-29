# Test git runs allow only the file protocol, widened per command for ext and loopback tests

`git-protocol-file-only` · Task · bug, testkit, git · running · Code-Burler-Review

## Seen

In the run of `test-git-hermetic-network`, Code-Review round 1 findings F1 and F2:
the hermetic test environment sets `GIT_ALLOW_PROTOCOL` to `file:ext:http`, not `file` alone,
because `ext::` origins and the refused loopback origins at `http://127.0.0.1:1` need it.
So a test git command still connects to a plain `http://` origin on any host.

## Idea

Allow `file` only, and give the `ext::` and loopback-http tests a way to widen the list for their own git commands.
`gitexec.childEnv` copies `os.Environ()`, and several of those tests run in parallel, so `t.Setenv` cannot do it; a per-command seam is needed.
