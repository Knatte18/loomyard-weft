```yaml
lens: fix-proposal
outcome: reported
```

Task: as the fix-proposal lens, test the reviewer's proposals the fixer carried out (F43, F45, F46, F47, F48) against concrete cases.

Findings:

1. **BLOCKING.** Changed text: D11, "It then reads its namespace's `/proc/mounts` and remounts read-only, the same way, every other mount whose filesystem type is not one of a named list of memory and kernel types…", together with "A mount step or the filter failing ends the runner before any command; D9's start probe runs both steps".
   - Summary: F43(2) remounts every mount listed in `/proc/mounts`, but the masks run first and hide submounts. The remount of a hidden mount then fails, so the runner ends on every run and the D9 probe refuses the start.
   - Evidence: on Neve, `findmnt` lists `/run/user/1000/doc` as `fuse.portal`. That type is not in the memory and kernel list, so the loop must remount it. Its mount point lies under `/run`, which the new tmpfs mask covers, so the path no longer resolves to that mount and the remount fails. By the new sentence, that ends the runner. The non-root `tier1` tests on Neve, and any farm host with a FUSE or other submount under a masked path, would never run a command.
   - The proposal needs the loop to skip mounts at or below a masked path. It also needs the remount to keep the mount's locked flags (`nosuid`, `nodev`, `noexec`, atime), which a remount inside a user namespace must preserve or the kernel refuses it.

2. **MEDIUM.** Changed text: Constraints, the `apt-get` bullet: "a `tier1` contract test runs the real `apt-get -s install` unprivileged and compares what lym reads with the recording. A held-lock answer needs a recording made as root, which no unprivileged contract test drives".
   - Summary: the contract test drives a different command than the one production reads. It also understates which answers need root.
   - Evidence: D8 has production read the output of `apt-get update` and of `apt-get … install -y …`. `-s` prints a simulation, in another form, so comparing it with recordings of the real install checks none of the answers the stand-in gives. Without `-s`, `apt-get update` and `install -y` both need root to write the package lists and to install. So every recording the installer stand-in answers needs root, not the held-lock one alone. On a host without apt, the test cannot run at all.

3. **LOW.** Changed text: Constraints, "a `tier1` contract test reads this host's real `/proc/swaps` and `/proc/mounts`".
   - Summary: the sentence does not say what the test compares, and a live host's contents never equal a recording.
   - Evidence: `PATTERN-test-stand-ins` says a contract test "compares what lym reads from it with the recording: the fields…". The text should name the fields the probe readers extract: a swap entry's presence, and a mount's type and source.

Checked and found sound:
- F45's wildcard address: Go treats `0.0.0.0` with network `tcp` as the unspecified address.
- F45's ban on loopback candidates: the host name candidate is a name, not an address, so the D6 `tier0` criterion holds.
- F43(3)'s seccomp filter: nothing in loomyard's tools uses `io_uring`, vsock or a 32-bit ABI.
- F47 and F48: no case breaks them.

Tool calls: none beyond my context. The Neve `findmnt` output and D8's `apt-get` commands were already in it.
