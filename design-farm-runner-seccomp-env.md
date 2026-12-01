# The farm runner's seccomp filter, core-dump limit and redirected environment

`farm-runner-seccomp-env` · Task · feature, gate, pattern · starting · Worktree-Create

Decision record: [Sketch](decision-farm-runner-seccomp-env.md)

Depends on: [`farm-runner-namespaces`](design-farm-runner-namespaces.md)

Filed from the Sketch `remote-gate-farm`.

Takes: farm-runner-namespaces' runner steps and farm-tier-run's runner entry. Of D11 it builds no_new_privs and the seccomp filter every process of the run inherits (AF_VSOCK socket refused, io_uring_setup refused, every non-native ABI refused, the RLIMIT_CORE setrlimit and prlimit64 rules), RLIMIT_CORE at 1 for the server, the runner and its tree, the environment the caller sends with session-inherited entries left out, the runner's PATH, HOME, TMPDIR, GOTMPDIR, XDG_*, GOCACHE, GOMODCACHE, GOPROXY, GOSUMDB, GOTOOLCHAIN=local and GOTELEMETRY, the run marker and slot replaced, gaterun's final override set applied after the tier env and the test-cache-off GOFLAGS rewrite with -mod=readonly appended, logging without commands' output and with runner-mode spawn lines naming the tier alone, and the logs kept in the RAM root. GOPROXY points at the file proxy of the run's GOMODCACHE cache/download and GOSUMDB is off, as D13 gives them; the module sending that fills it is farm-caches-modules'.
Delivers: A farm run that creates no vsock socket, writes no core dump, logs no output and sees only the environment D11 names, every Go cache under the RAM root; PATTERN-gate-farm in PATTERN.md with its check.
Exports: gaterun's final override set.

The part changes these packages:

- internal/farmserve (about 900 changed lines)
- internal/gaterun (about 150 changed lines)
- cmd/lymfarm (about 30 changed lines)
