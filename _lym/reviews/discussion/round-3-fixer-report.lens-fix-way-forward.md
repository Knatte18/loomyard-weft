```yaml
lens: fix-way-forward
outcome: reported
```

Lens fix-way-forward: checking that each refusal, step, row and test this fix added can be reached and leads somewhere.

**Findings**

1. **MEDIUM**: the new D11 tier1 criterion can't pass on Neve as written.
   - **Changed text:** the D11 criterion "cannot write to a second disk-backed or injected writable mount, such as a bind mount of a test directory the non-root mode makes through the probes' injected set before the runner's mount steps".
   - **Problem:** a test directory is a tmpfs bind mount on Neve. D11's new remount step leaves `tmpfs` writable by its type list, so the run can still write there and the test fails.
   - **Evidence:** on Neve `TMPDIR` is empty, so `os.TempDir()` is `/tmp` (`internal/lymtemp/root.go:36`). `findmnt` shows `/tmp tmpfs rw,noatime`. A bind mount takes its source's filesystem type. D11 says it remounts only mounts "whose filesystem type is not one of a named list of memory and kernel types (`tmpfs`, …)".
   - **Way forward:** the criterion has to name a directory on a disk filesystem. Otherwise the injected mount has to be marked for read-only by path, not by type.

2. **MEDIUM**: the Septim recordings have no step that obtains them.
   - **Changed text:** the Constraints bullet "the operator records them on Septim before the implementation run", the new Auto-mode assumption "the request goes to the operator through the parent, and its answer is recorded here", and the D9 criterion "every probe content is a recording".
   - **Problem:** no one in the record sends the request, and nothing says what the implementation run does if the recordings are missing.
   - **Effect:** the D9 tier1 test needs a Windows-drive `drvfs` recording and a `wsl.conf` recording. Only Septim can produce them, and an implementer can't make them, so the criterion stays unreachable until someone else acts.
   - **Evidence:** the record's own text says these "can only be recorded on a WSL machine". No decision, criterion or note asks for them; the D21 board note doesn't list them.

3. **LOW**: the seccomp refusal names no way forward.
   - **Changed text:** D9 "then make the runner's mounts and install its seccomp filter", and D11's Evidence "D9's probe refuses a start without it".
   - **Problem:** on a kernel without seccomp, the start script stops at the machine exit code every time, and the cause line names no step the operator can take.
   - **Evidence:** D9 says "Any probe failing stops the server with a line naming the cause". D19's setup doc lists only `.wslconfig`, `wsl.conf` and the power settings, and none of them changes seccomp support. That Septim's kernel has seccomp is itself recorded as unverified.

4. **LOW**: the read-only remount must keep each mount's locked flags.
   - **Changed text:** D11 "remounts read-only, the same way, every other mount", which fails runs if done naively.
   - **Problem:** in the non-root mode the runner runs inside a user namespace. There a bind remount that drops a mount's existing `nosuid`, `nodev` or `noexec` flags fails with EPERM. D11 says a failed mount step "ends the runner before any command", so every tier1 farm test would fail. The record doesn't say the flags are carried over.
   - **Evidence:** on Neve, `/dev/shm` is mounted `nosuid,nodev`. `unshare -Urm sh -c 'mount -o remount,bind,ro /dev/shm'` succeeded because util-linux `mount` carries the existing flags. A raw `mount(2)` call with only `MS_REMOUNT|MS_BIND|MS_RDONLY` gets no such help.

**Tool calls**
- I grepped `internal/lymtemp` for its root path and listed mount options, to see which filesystem a test directory sits on. My context lacked both.
- I listed mount options for `/`, `/boot/efi`, `/tmp`, `/dev`, `/dev/shm`, `/run` and `/run/user/1000`, printed `TMPDIR`, and ran unprivileged read-only remounts of `/boot/efi`, `/dev/shm` and `/tmp`. This checked whether the new remount step can run in the non-root mode, which my context hadn't shown.
