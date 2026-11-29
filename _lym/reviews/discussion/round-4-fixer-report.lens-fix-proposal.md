```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged each reviewer proposal the fixer carried out as proposed (F49, F50, F51, and parts (1) to (3) of F52).

Proposals checked:
- F49 (skip rule for hidden mounts, exempt type list written in full, Evidence, criterion): one finding, LOW.
- F50 (the seccomp filter keeps `RLIMIT_CORE` at 1 by returning errno 0): one finding, LOW.
- F51 (new `PATTERN-gate-farm` text): no finding. Every non-file item the record sends counts as a run setting, and the closed list now covers only files.
- F52 (1), the field-location contract test: one finding, LOW.
- F52 (2), the real tmpfs inside the server's user namespace: two findings, both MEDIUM.
- F52 (3), the `apt-get update` contract test: one finding, MEDIUM.
- F52 (4): the parent's Septim decision replaced it, so the fixer did not carry it out as proposed. Not checked.

Findings:

1. MEDIUM. Constraints, non-root mode ("A test starts it in an unprivileged user and mount namespace … where it mounts the RAM root's tmpfs for real"), against the D2 tier1 criteria.
   The start-script tests can no longer start a server.
   The D2 tests run the start script "as the current user, without the `wsl` prefix", and that script execs the server.
   Once the RAM-root seam is gone, the non-root server mounts a tmpfs, which fails with EPERM outside a user namespace.
   Before the change the seam skipped that mount.
   Nothing says the test must start the start script itself inside the user and mount namespace.
   This affects the fetch, probe, connect, reuse and handoff/drain cases.
   Evidence: the changed Constraints text, the unchanged sentence "a test runs it as the current user, without the `wsl` prefix", and D2's start script, which execs the server.

2. MEDIUM. The D10 criterion "a start finding the RAM root already mounted keeps one mount … on a real tmpfs the server mounted in its user namespace".
   The killed-server case cannot happen as described.
   Each server start runs in a mount namespace of its own, and the server is the only process in it.
   Killing the server ends that namespace and its tmpfs, so the next start never finds the root mounted.
   Only D7's re-exec keeps the namespace.
   The record would need to name one of two approaches: the re-exec path, or a namespace that outlives one start.
   One way is a holder process that both starts run inside.
   Evidence: D10 says the start finds "a tmpfs already mounted at the RAM root, left by a killed server or by the server before a re-exec". The changed Constraints sentence starts the server, not a holder, in the namespace.

3. MEDIUM. Constraints `apt-get` bullet ("compares the exit code and whether the output names a held lock with the update answer's recording"), against the new Open risks recording steps.
   No one records the plain, successful `apt-get update` answer that the contract test compares against.
   The Open risks steps record only the held-lock update and install answers and the install answer.
   Evidence: the new Open risks bullet lists `apt-get update` only "while a second root shell holds the locks".

4. LOW. D11's `RLIMIT_CORE` sentence (`prlimit64` "with a non-null new limit … return 0 without running").
   Take a `prlimit64` call whose old-limit pointer is also non-null, such as Python's `resource.prlimit(pid, RLIMIT_CORE, (0, 0))` or `prlimit --core=0`.
   It gets success, but its old-limit buffer is never written, so the caller reads uninitialised memory as the previous limit.
   A save-and-restore sequence then restores a garbage value, which the filter skips again.
   It is harmless to the bound, but a test that reports the old limit misreads it.
   The record could say that such a call returns an error, and keep errno 0 only when the old-limit pointer is null.
   That still covers `ulimit -c 0`: glibc's `setrlimit` and Go's `syscall.Setrlimit` both pass a null old limit.
   Evidence: prlimit64's fourth argument is the output pointer, and `SECCOMP_RET_ERRNO` skips the call (D11 Evidence).

5. LOW. The F52 (1) contract test ("checks that the fields it reads, a swap entry's file name … are found where the recordings have them; it requires no equal swap presence").
   tier1 runs go to the farm, and on Septim with `swap=0` the real `/proc/swaps` holds only its header.
   There the swap-field check compares nothing, so where tier1 actually runs only the header layout is checked.
   Evidence: D19 sets `swap=0`; D16 lets tier1 go to the farm.

6. LOW. The new D11 criterion clause ("the runner starts while the old `/proc` holds a submount, such as Neve's `binfmt_misc` mount").
   On a host with no such submount the clause passes without testing anything.
   No step makes sure the submount is there or reports it missing.
   Evidence: the criterion text depends on the host for its precondition.

Tool calls:
- grep of the Go 1.26 runtime, `syscall` and `os` sources and the repository for `RLIMIT_CORE`/`Prlimit`/`Setrlimit`, to check whether Go or the repository's own code sets the core limit in a way the F50 filter would break. My context held neither source. Only `internal/proc/memorycap_linux.go:274` sets a limit, and it sets `RLIMIT_DATA`, which the filter does not affect.
