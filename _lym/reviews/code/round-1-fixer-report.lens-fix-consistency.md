Task: check the fix commits for agreement with their surroundings (fix-consistency lens).

**Finding 1 — LOW.** The changed text is the `TestFarmRunRoute` doc comment, `internal/farmwire/route_enforcement_test.go:32-33`, and its twin is the file header at line 3.
- **Summary:** the fix extended the function's doc comment and the test's assertions to cover the `/etc/ssh/ssh_config.d` owned copy, but left the file header at line 3 reading "…and a farm runner masks /run." The header now describes less than the file enforces.
- **Evidence:** a grep for "masks /run" shows line 3 unchanged, while the doc comment and the assertion at line 53 now cover the owned copy.

Everything else checked is consistent:
- The `maskSize` comment now covers the owned-copy use at `namespace_linux.go:133`.
- The `PrepareRunNamespace` doc already mentions `OwnedCopies`.
- The `coverWithOwnedCopy` doc says an entry that is not a readable regular file is left out, which matches the new `logger.Warn` lines.
- The `DefaultMountSteps` entry at `launch.go:46` matches the literal the test asserts.
- `farmserve/doc.go:16` ("masks /run and refuses a vsock socket") describes interop protection only, so it is not stale.

Throwaway repositories created: none.

Tool calls made:
1. `grep -rn` for "masks /run", "mask /run" and `OwnedCopies` across `.go` and `.md` files. My context lacked the other files that reference them, such as `doc.go` and `launch.go`.
