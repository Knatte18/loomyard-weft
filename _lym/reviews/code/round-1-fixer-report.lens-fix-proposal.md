```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review proposals the fixer carried out as proposed (F2 the stamped-binary seam, F5 the comment).

**BLOCKING: F2's stamped build leaves about 195 MB behind in `/var/tmp` on every run**

- **Changed text:** `internal/creelcli/smoke_broker_test.go`, `newBrokerHub`, `lym: lymbin.BuildWithLDFlags(t, stamp)`.
- **Cause:** the build runs after `t.Setenv("HOME", home)`, where `home` is `outside/home`.
  - A non-empty ldflags always runs `go build` (`lymbin.go`, `buildOnce`), which inherits that `HOME`.
  - GOPATH then resolves to `<seeded home>/go`, so the build fills an empty module cache there.
  - Module cache directories are read-only, so the `_ = os.RemoveAll(outside)` cleanup fails silently and `home/go` stays.
- **Why it is new:** the old `lymbin.Build(t)` used the gate's prebuilt binary and built nothing in gate runs.
- **Evidence:**
  - `du -sh /var/tmp/lym-broker-*` shows five directories of 195M each, all dated today between 18:33 and 18:37.
  - `lym-broker-3486584510` is the directory named in the red-check failure output. It holds only `home/go/pkg/mod/...`, with `dr-xr-xr-x` module directories.
- **Other effect:** every run also re-downloads all modules, so the test now needs the network or a module proxy.
- **The approval store itself:** `approvals` was removed. Only the module cache survives.
- **Suggested change:**
  - Build before the two `t.Setenv` calls. Compute `approvalStore` and `stamp` right after `outside` is made, call `lymbin.BuildWithLDFlags` there, and use the result in the `brokerHub` literal.
  - Re-run the test and check that no new `/var/tmp/lym-broker-*` directory remains.
  - The existing leftovers need `chmod -R u+w` on each literal path before `rm -r`. Some may belong to other sessions' runs, so check that before removing them.

F5's rewritten comment: no findings.

Extra tool calls:
1. `ls -ld /var/tmp/lym-broker-*` and a grep of `KillOnCleanup`: my context did not show whether the test's directory is really removed.
2. `ls -lAR` of the leftover directories: my context did not show their contents.
3. `du -sh` and `go env`: my context did not show their size or where the module cache normally lies.

I created no throwaway repository.
