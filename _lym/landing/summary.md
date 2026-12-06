# Name both errors when a farm runner starts in neither user namespace

## What changes and why

A farm server started as the unprivileged farm user on septim fails its start probe with
`fork/exec /var/lib/lymfarm/lymfarm: operation not permitted`, although the machine allows unprivileged user namespaces.
The server first starts each runner in a user namespace of its own, and starts it in the server's own namespace after a refusal.
That second start always fails for a server without capabilities.
The reported EPERM is the second start's error.
The error that refused the first start, the one that names the real cause, was dropped.

- `startInNamespaces` in `internal/farmserve/launch.go` now returns an error that names and wraps both starts' errors
  when the fallback fails too: `in a user namespace of its own: …; in the server's user namespace: …`.
  The start probe and a run's start both report it, so the next failure on septim names its cause.
  A nested start that fails for any other cause, or that starts, behaves as before.
- `TestStartInNamespaces` (tier0) covers the four outcomes of the fallback; the row whose fallback also fails fails before the fix.
- `TestStartProbes` gains a row that runs `lymfarm --probe` as the test's own user with no capability and no outer user namespace,
  as a farm machine starts the server.
  Every other farm test starts the server in a user namespace that holds the mount and network capabilities,
  where the fallback start succeeds and hides a failing first start.
  The row uses a new `lymbin.StartUnprivilegedFarm`; `PATTERN.md` and `pattern/PATTERN-test-isolation.md` name it beside `lymbin.StartFarm`.

## Design decisions

- No fix for septim's failure itself ships here.
  The suspected cause, that Go cannot raise the runner's ambient capabilities in a fresh user namespace, does not hold:
  Go's fork adds each ambient capability to the inheritable set with `capset` before `PR_CAP_AMBIENT_RAISE`,
  and a fresh user namespace holds every capability as permitted.
  The new no-capability probe row passes on a Linux host that allows unprivileged user namespaces with no AppArmor restriction,
  so the failure is specific to septim's setup and no test here fails before a fix.
  A plausible cause is Ubuntu's AppArmor restriction of unprivileged user namespaces, under which `unshare` has a profile of its own
  while an unconfined binary gets no capability in its new namespace; that stays unverified until the farm reports the first error.

## To check or run by hand

- On septim, start the farm again with this build and read the start probe's line: its first error names why the runner's own user namespace was refused.

## Merge danger

**Door:** two-way
**Blast radius:** farm
