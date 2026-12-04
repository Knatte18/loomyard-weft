## Goal

```markdown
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
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-04): Root-mode test skips under a hard core limit of 0; gate prelude fix is its own task

Decision: Option A: the new user-namespace root-mode test skips, naming the cause, whenever the hard core-file limit is below 1; the old non-root umask test stays as it is. LimitCoreDumps is not touched. The gate prelude change to a soft-only limit ('ulimit -S -c 0') is filed by the parent as a task of its own; once it lands the skip no longer fires under a gate.

Rationale: Raising a hard rlimit needs CAP_SYS_RESOURCE in the initial user namespace; the prelude is gate code outside this task, and a skip keyed on the limit itself lifts on its own once the prelude changes.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
