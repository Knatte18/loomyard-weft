# Card 4 — area-restrict

**Create:**
- `plan:internal/areaengine#LandlockABI` -> `func LandlockABI() (int, error)`
- `plan:internal/areaengine#CheckKernel` -> `func CheckKernel(abi int, err error) error`
- `plan:internal/areaengine#Restrict` -> `func Restrict(rules []Rule) error`
- `plan:internal/areaengine#areaFilter` -> `func areaFilter() []unix.SockFilter`
- `plan:internal/areaengine#nativeAuditArch` -> `const nativeAuditArch = unix.AUDIT_ARCH_X86_64`
- `plan:internal/areaengine#foreignSyscallBit` -> `const foreignSyscallBit = 0x40000000`
- `plan:internal/areaengine_test#TestCheckKernel` -> `func TestCheckKernel(t *testing.T)`

**Extends:**
- `internal/areaengine/doc.go`

**Uses:**
- `internal/areaengine#HandledAccess`
- `internal/areaengine#Rule`

**Intent:** The kernel check of D3 and D15, and the one restriction sequence of D3, D4 and D6 that the launcher and the attach client apply.

`LandlockABI` asks `landlock_create_ruleset(NULL, 0, LANDLOCK_CREATE_RULESET_VERSION)` and answers the ABI or the errno.
`CheckKernel` is its pure judge: `EOPNOTSUPP` or `ENOSYS` refuses naming Landlock as disabled or absent, an ABI below 9 refuses naming the ABI the kernel reports and that the area needs ABI 9;
both name the way forward: boot a kernel of Linux 7.1 or later. ABI 9 and above pass.
No barrier exists for a lower ABI (D15).

`Restrict` runs on a thread locked with `runtime.LockOSThread`, in the order D3 fixes (measured, Constraints):
1. `prctl(PR_SET_NO_NEW_PRIVS)` on the calling thread;
2. `landlock_create_ruleset` handling `HandledAccess` and the scopes `LANDLOCK_SCOPE_ABSTRACT_UNIX_SOCKET` and `LANDLOCK_SCOPE_SIGNAL`, and no network right, so TCP and UDP stay open (D6, D16);
   one `LANDLOCK_RULE_PATH_BENEATH` rule per `Rule`, its parent opened `O_PATH|O_CLOEXEC`, the access masked to what the kernel admits for a file when the rule is a file;
   `landlock_restrict_self` with `LANDLOCK_RESTRICT_SELF_TSYNC`, since lym is built with cgo and `syscall.AllThreadsSyscall` refuses there;
3. the static seccomp filter of D4 through `seccomp(SECCOMP_SET_MODE_FILTER, SECCOMP_FILTER_FLAG_TSYNC)`, a thread it could not reach named by its id as `internal/farmserve`'s `installRunFilter` does.
A missing rule path fails the restriction naming the path.
`LANDLOCK_RESTRICT_SELF_TSYNC` is the kernel header's flag value, one named constant, since `golang.org/x/sys` v0.45.0 may lack it.

`areaFilter` is a classic BPF program with no listener and no `connect` or `io_uring_setup` rule (D4):
a system call whose architecture is not `nativeAuditArch` returns `ENOSYS`;
on amd64 a number carrying `foreignSyscallBit` (x32) returns `ENOSYS`;
`clone3` returns `ENOSYS`, so glibc and Go fall back to `clone`, which names no cgroup;
every other call is allowed.
The two arch constants live in per-architecture files, `_linux_amd64.go` and `_linux_arm64.go` (arm64: `AUDIT_ARCH_AARCH64`, `foreignSyscallBit` 0), as `internal/farmserve` keeps its own; the label-resolving program builder is this package's own copy, since `farmserve`'s is unexported and that package is a farm server's.
Off Linux, `LandlockABI` answers `errors.ErrUnsupported` and `Restrict` refuses, so no area runs there.

`TestCheckKernel`, tier0, under 0.05 seconds added to one `tier0` run, rows: `EOPNOTSUPP` refuses naming Landlock disabled and Linux 7.1; ABI 8 refuses naming ABI 8, ABI 9 and Linux 7.1; ABI 9 and ABI 11 pass.
The restriction itself has no test of its own here: the tier2 flow test (card 13) asserts every thread's `NoNewPrivs: 1`, the domain, the `clone3` and foreign-ABI `ENOSYS`, and the denied connects, skipping on a kernel below ABI 9 as the Constraints admit.

**ImpactSummary:** New Linux-only members in areaengine with no caller until the launcher (card 11) and the attach client (card 16).
