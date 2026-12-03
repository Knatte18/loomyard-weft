# A test farm in root mode through a user namespace

`farm-rootmode-userns-test` · Task · enhancement, farm, testkit, pattern, dotnet

Depends on: [`farm-rootmode-dotnet-test`](design-farm-rootmode-dotnet-test.md)

## Seen (2026-12-03, farm-rootmode-dotnet-test)

No gate tier can run a root-mode farm on the gate host, so no test catches a fault such as the umask-077 toolchain modes `farm-dotnet-exec-denied` fixed:
tiers run as uid 1000, sudo needs a password, and no `lymfarm-run` user exists.
Root mode needs real root for `useradd`, a chown to another uid, and the fixed paths `/var/lib/lymfarm`, `/var/lib` and `/srv/lf`.
`lymbin.StartFarm` maps only the test's own uid into its user namespace, so a test farm cannot drop to a second uid.
The host has a subuid range for its user and setuid `newuidmap` and `newgidmap`.

## Idea

- Give `lymbin` a farm start that maps the user's subuid range, so the server is namespace root and the run user a second mapped uid.
- Its start script puts tmpfs over `/srv` and the farm's `/var/lib` directories and binds an `/etc/passwd` holding `lymfarm-run`.
- A tier2 upkeep-only test runs the dotnet fixture under umask 077 through that server, and skips with a stated reason on a host with no subuid range.
- Widen `lymbin`'s os/exec exemption in `PATTERN-test-isolation` to cover `newuidmap` and `newgidmap`.
- A root-mode step that fails inside a user namespace is reported in the run's change description, not worked around.
