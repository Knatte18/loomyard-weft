```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the F1 change, which passes `unix.MSG_CMSG_CLOEXEC` instead of `0` to `unix.Recvmsg` in `dialFromTent` (`internal/farmlisten/tentpeer_linux_test.go:98`).

No findings.

- **Step-through:** `Recvmsg` with `MSG_CMSG_CLOEXEC` installs the received descriptor with `FD_CLOEXEC` set. `ParseUnixRights` returns that same descriptor number. `os.NewFile` wraps it. `net.FileConn` duplicates it, and Go's duplicate is itself close-on-exec. `received.Close()` then closes the original. The returned `conn` behaves as before.
- **Failure paths:** The error branches (`Recvmsg`, `ParseSocketControlMessage`, `ParseUnixRights`, `FileConn`) are unchanged. The flag only affects the descriptor's close-on-exec state, so it adds no new failure mode.
- **Compile and behaviour:** The tier-1 run in the transcript compiled and passed all 8 subtests with none skipped, so the constant resolves in `golang.org/x/sys/unix` and the file builds on Linux. The file is Linux-only, so a missing constant on another platform cannot matter.
- **Callers:** The signature of `dialFromTent` is unchanged and every caller is unaffected.
- **Red-check:** No assertion was added, changed or moved. The fix tightens descriptor hygiene, which no assertion observes, so there is nothing for a red-check to break.

Tool calls made: none. My context already held the changed file and the gate output.
