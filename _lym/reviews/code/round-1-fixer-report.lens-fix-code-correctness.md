```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fix's changed code (fix-code-correctness).

**1. BLOCKING: the stamped build in `newBrokerHub` leaves about 195 MB under `/var/tmp` on every run, and the cleanup cannot remove it**

Changed text: `hub := &brokerHub{..., lym: lymbin.BuildWithLDFlags(t, stamp), ...}` in `internal/creelcli/smoke_broker_test.go`.

- **Cause:** the build runs after `t.Setenv("HOME", home)`, and `home` is `outside/home`. A stamped build never uses the prebuilt binary (`lymbin.go` `buildOnce`), so `go build` now always runs with that HOME.
- **Effect:** GOPATH, the module cache and the build cache resolve under `outside/home`. The build therefore starts cold and downloads every module.
- **Leftover:** module cache directories are `dr-xr-xr-x`, so `t.Cleanup`'s `_ = os.RemoveAll(outside)` fails, and the error is discarded.
- **Evidence:** `/var/tmp/lym-broker-3486584510` is the directory named in the red-check's failure message. It still exists at 195M and holds `home/go/pkg/mod/...` with read-only package directories. Four more `lym-broker-*` directories of 195M each are there, dated 18:33 to 18:37 today.
- **Why it wasn't visible before:** `lymbin.Build(t)` returned the gate's prebuilt binary (`prebuilt_lym: true` on tier2), so no build ran under the seeded HOME.
- **Why it matters:** this is a much larger per-run leftover than the one the task removes. It also makes `_lym/landing/summary.md`'s "in a directory of its own, which its cleanup removes" false. The cold build probably accounts for much of the 345 s run time, though I did not measure that.

**Suggested change:** create `approvalStore` and the stamp, and call `lymbin.BuildWithLDFlags`, after `outside` is made but before `t.Setenv("HOME", home)`. Pass the resulting path into the `brokerHub` literal. The build then uses the real Go caches. The linux skip stays above it.

The existing `lym-broker-*` directories need `chmod -R u+w` before `rm -r` on each literal path. First check that each one has no running owner, since other sessions may be running this test.

No other correctness findings. The store assertion fails when the `cli` stamp is wrong, and the removed symbols leave no caller behind (the gate's vet passed).

Throwaway repositories created: none.

Tool calls:
1. Listed `/var/tmp/lym-broker-*` and a real store entry's permissions, to see whether cleanup leaves anything behind; my context had no view of either.
2. Sized one leftover directory, listed its module cache permissions and read `go env`, to identify the leftover and its cause; my context lacked both.
