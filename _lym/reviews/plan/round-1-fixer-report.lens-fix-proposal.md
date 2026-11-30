```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out as proposed (fix-proposal lens).

**1. BLOCKING. F16, card 7 unpack, which now refuses "an entry ... whose parent path runs through a symlink an earlier entry of the stream made, checked with `Lstat` on each parent component below `tree`".**
- Summary: the check covers only parent components. A symlink in the last component of a path still lets a write escape `tree`.
- Case: entry `link -&gt; /etc/passwd` (symlink), then a regular entry `link`. The second entry's parent is `tree`, so it passes the check. Opening `tree/link` to write it follows the symlink and writes `/etc/passwd`.
- A hard-link entry (`TypeLink`) whose `Linkname` lies outside `tree` escapes the same way.
- The production server runs as root (card 5), so F16's premise is still open.
- Evidence: the changed card 7 text quoted above. The new row tests only "a symlink to a directory outside `tree` and then a file under the link".
- To close it, the unpack must also refuse to write through an existing symlink in the final component (for example `O_NOFOLLOW`, or Lstat-and-remove first). It must refuse any entry type other than a regular file, a directory or a symlink. Card 2 says `WriteWorktreeTar` writes only regular files and symlinks.

**2. BLOCKING. F8, card 7: "a buffer holding more than `farmwire.RunBufferBytes` ends that run with no verdict, as the listener's relay does on card 8".**
- Summary: the 8 MiB cap now applies to the tree upload, where the farm's unpack falling behind the network is the normal case.
- Case: a worktree of tens of thousands of files arrives at link speed. The unpack does an `Lstat` per parent component plus a create per entry, and it falls more than 8 MiB behind well before the stream ends.
- That run ends with no verdict and reruns locally. So every large-tree run does a wasted farm attempt and then a full local run.
- Card 8's cap guards output going to a local socket client, where a stall is a fault. The upload has no backpressure, because the farm cannot slow the sender on the shared connection.
- Evidence: the changed card 7 paragraph, and card 8 line 40 (D3's cap is for "one stalled gate client").

**3. BLOCKING. F6 and F12 together, card 11.**
- Changed text, first part: the deadline is "the timeout plus twice `request.farmGrace` plus a setup allowance of one named constant".
- Changed text, second part: the row "with `request.timeoutUnit` and `request.farmGrace` both shortened, returns `noVerdict` at the caller's deadline".
- Summary: F12's setup allowance is a production named constant that the row does not shorten. So the tier0 row again waits out a production duration, which is F6's premise.
- Evidence: the two changed sentences above, and `PATTERN-test-speed` as cited in F6.
- `testRequest` needs a field for the setup allowance too, set short in the row.

**4. MEDIUM. F2 and F9 together, cards 11 and 4.**
- Changed text: card 11 strips `XDG_RUNTIME_DIR` and `DBUS_SESSION_BUS_ADDRESS`, and sends the tier's memory limit.
- Changed text: card 4 says "a command whose scope cannot start under its memory cap gives `proc.ErrMemoryCap` ... no verdict".
- Summary: a memory cap above 0 needs a user scope through `systemd-run`. `systemd-run` reaches the user manager through exactly the two variables card 11 strips.
- So every tier with `memory_mb` set gets no verdict on the farm on every call. It pays a full farm lease and tree send, then reruns locally. Card 12's `farmRoute` still sends such tiers to the farm.
- Evidence: `internal/proc/memorycap_linux.go:30` (`systemdRun`) and `:61-62` (`userBusEnvPrefixes` are DBUS and XDG), and `internal/proc/memorycap.go:42-48`.
- `farmRoute` should keep a tier with `memory_mb` &gt; 0 local until D11.

**5. MEDIUM. F1, card 5's `sweep`, which now keeps `FarmGoCacheDirName` and `FarmGoModCacheDirName`.**
- Summary: both caches now persist in the 16g tmpfs and nothing trims them, because card 7 says "D13's trim belongs to another part".
- Case: once the build and module caches grow past about 12 GB, every lease fails card 7's 4096 MB free-space check and answers busy. The farm then refuses every run.
- Go's build cache drops only entries unused for days, so it does not prevent this.
- Evidence: card 7, "checks the RAM root's free space against 4096 MB ... answers busy", and card 5's `FarmRAMRootSize = "16g"`.
- A bound is needed: clear both caches when free space falls short, or state the limit explicitly.

**6. MEDIUM. F21, card 10: `longWait` "counts only records whose `HostOr(caller)` is the caller".**
- Summary: a call with any farm tier loses that tier's records. `ranEveryListedTier` then sees a listed tier missing and returns false.
- Once a hub routes tiers to the farm, almost no call counts as full, so `longWait` stays false and the long-wait cap choice is effectively disabled.
- Evidence: `internal/gatecli/detachfront.go:544-557`; a call that lacks a listed tier is skipped.

**7. MEDIUM. F4, card 7's rewritten row, where `sleep 600` "returns a result whose timeout flag is set".**
- Summary: the runner's deadline is timeout plus grace, counted from inside the runner. The server's kill comes at timeout plus twice the grace, counted from the runner's start.
- So the runner has one grace to cover its own start-up (lymtemp, pool, decode), the kill, the pipe wait delay and the result write.
- With the "short timeout and grace" the row uses, a grace below the request's pipe wait plus start-up lets the server kill the runner first, and the row sees no result.
- Evidence: card 6, "the timeout plus the grace (D12)"; card 7, "outlives its timeout plus twice the grace"; card 1, `RunRequest` carries "the pipe wait delay".
- The row needs a grace stated above the pipe wait delay.

**8. LOW. F7, card 8's added doc text: "relays runs over the listener's unix socket, and drains before it exits".**
- Summary: the socket and the drain land on card 9, so between cards 8 and 9 the package doc describes behaviour that does not exist yet.
- Evidence: the changed card 8 Intent sentence; card 9 is where `serveSocket` and `drainWhen` are created.

Tool calls:
- One grep of `internal/proc/memorycap*.go`, the gate config and the `cmd/lym` tests. My context lacked how a memory-capped scope starts (needed for finding 4) and whether any scan enforces the farm-start rule.
