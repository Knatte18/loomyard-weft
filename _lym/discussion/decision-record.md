## Goal

````markdown
## Seen (2026-12-06, septim)

After 653960392 ("Run the gate farm as an unprivileged farm user, never root"), septim was set up with the new `lymfarm-setup.cmd`,
and `lym gate farm start` started the server as `lymfarm`.
The server's start probe fails, so no farm connects and every tier2 run goes local:

```
lymfarm: farmserve: the machine failed a start probe:
a runner's namespaces, mount steps or seccomp filter failed: fork/exec /var/lib/lymfarm/lymfarm: operation not permitted:
```

`lymfarm --probe` prints the same.
The machine allows unprivileged user namespaces: as `lymfarm`, `unshare -U -r -m -p -f true` and `unshare -U -r -n true` both pass.
WSL2 kernel 6.6.87.2-microsoft-standard-WSL2, Ubuntu 26.04, `user.max_user_namespaces` 123569.

## Likely cause (unverified)

`runnerAttributes` in `internal/farmserve/launch_linux.go` sets `AmbientCaps` CAP_SYS_ADMIN and CAP_NET_ADMIN in both forms.
Raising an ambient capability needs it in the process's permitted and inheritable sets.
A child in a fresh user namespace holds every capability as permitted but inherits an empty inheritable set,
so Go's `PR_CAP_AMBIENT_RAISE` fails with EPERM before exec.
The fallback without a user namespace then fails too, since a non-root server holds no CAP_SYS_ADMIN for `CLONE_NEWNS`.

## Decision

- The farm server running as a non-root user passes its start probe on a machine that allows unprivileged user namespaces, as septim does.
- A test reproduces the failing start as a non-root user before the fix and passes after it.
- No root and no setcap on the farm machine.
````

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-06): No test seam

Decision: The failure does not reproduce on this host, so no test fails before the fix. Ship the change that makes the start probe report the nested attempt's error beside the fallback's, so the next failure on septim names its cause. Keep the TestStartProbes row as a passing guard. No other fix in this run.

Rationale: septim is offline, so its facts cannot be read now; the entry's guessed cause does not hold, and the real cause needs the lost first error.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
