# Test git runs allow only the file protocol, widened per command for ext and loopback tests

`git-protocol-file-only` · Note · bug, testkit, git

Depends on: [`test-git-hermetic-network`](design-test-git-hermetic-network.md)

## Seen

In the run of `test-git-hermetic-network`, Code-Review round 1 findings F1 and F2:
the hermetic test environment sets `GIT_ALLOW_PROTOCOL` to `file:ext:http`, not `file` alone,
because `ext::` origins and the refused loopback origins at `http://127.0.0.1:1` need it.
So a test git command still connects to a plain `http://` origin on any host.
The `internal/gitkit/hermetic.go` header says the environment reaches no hosted origin, and `promptlessNetworkFreeEnv` calls it network-free, which is not true for http.

## Idea

Allow `file` only, and give the `ext::` and loopback-http tests a way to widen the list for their own git commands.
`gitexec.childEnv` copies `os.Environ()`, and several of those tests run in parallel, so `t.Setenv` cannot do it; a per-command seam is needed.
Until then, reword the header and the slice name to say which transports are refused.
