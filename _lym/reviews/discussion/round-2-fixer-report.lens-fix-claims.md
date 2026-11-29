```yaml
lens: fix-claims
outcome: reported
```

1. **MEDIUM**: the claim in D11 that a run sees "no disk-backed writable path" doesn't hold.
   - The added text says that after masking `/run/WSL`, `/mnt/wslg`, `/tmp`, `/var/tmp` and `/dev/shm`, a run sees "no disk-backed writable path".
   - On Neve, `find / -xdev -type d -perm -0002` lists `/var/crash` and `/var/metrics`, both world-writable on the ext4 root, besides `/tmp` and `/var/tmp`. Ubuntu ships `/var/crash` mode 1777 for apport, and WSL2's Ubuntu image presumably has it too (not checked on Septim).
   - The mask list leaves them out, so a run as the run user can still write to WSL2's disk.
   - D11 also says only "it creates an unprivileged run user once". It never says that user has no home directory on disk, which is another possible writable path.
   - The same unbacked guarantee went into the `PATTERN-gate-farm` text ("a run stays in RAM ... whose mounts mask the filesystem sockets").
   - Fix: either mask every world-writable directory on the root filesystem plus the run user's home, or narrow the claim.
2. **LOW**: D12's "its own invocation dirs stay for `emptyTierFailure`, `noTestNotice` and the record's `RunDir`" names `noTestNotice` as a caller-side reader, which it isn't.
   - `noTestNotice` (`internal/gatecli/tierrun.go:704-705`) returns "" unless the tier's counter is `vstest`, and D16 keeps every `vstest` tier local.
   - It is also called inside the command loop (`tierrun.go:679`), which the runner runs in a farm attempt, not the caller.
   - The claim came over from the reviewer's fix. It is inert, but it states something about the code that isn't so.
3. **LOW**: D2's fixed shortcut target `wsl -d Ubuntu -u root -- bash /var/lib/lym-farm/start` hard-codes the default install directory.
   - The added sentence says the script is written "to `start` in the install directory", and the pairing carries that directory, which can differ from the default (the Constraints' test install directory).
   - So the shortcut and the written script can name different paths.
   - The claim holds only for the default directory, and the text doesn't say so.

Every other added claim checks out:
- **Mount namespace:** the `exec_linux.go` lines 466–478 branch, `findmnt` printing `shared` for `/` and `/proc`, and slave propagation in a user namespace all hold.
- **Queue tickets:** `outranked`'s `<= priority` skip backs "a rank-0 ticket outranks nobody".
- **Guard settings:** the watchdog is off for `-bench`/`-fuzz` (`watchdog.go:161`), and `gate.busy_quit_sec` and `gate.memory_quit_mb` exist (`gateslot/config.go:34,37`).
- **Go install:** the `GOROOT` links, the 77M/264M sizes, `dpkg -S` and `statically linked` match the fixer's output.
- **Shortcut target:** the fixed target is 53 characters, and the 376-character loader figure matches the fixer's measurement.

Tool calls:
- Read `noTestNotice` and `watchdogApplies`, and grepped the record's run-user wording, because my context lacked `noTestNotice`'s body and the watchdog's exemption rule.
- Listed world-writable directories on Neve's root filesystem to test the "no disk-backed writable path" claim, which nothing in my context showed.
