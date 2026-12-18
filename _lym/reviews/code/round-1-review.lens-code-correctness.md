```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with a concrete input, including the failure of each call it makes.

**Per function or branch: the case I ran, and whether it is correct**

- **`lymrelease.Share`, missing share or missing release directory** → `os.Stat` returns ErrNotExist, so it returns (false, nil). Correct.
- **`Share`, machine not linked** → `Trusted` returns linked=false, so it returns (false, nil). Correct.
- **`Share`, release signed by another key** → `Verify` fails and it returns (false, nil). The error goes unlogged, which the doc allows. Correct.
- **`Share`, installed lym is a hand deploy** → `fileHashesTo` returns false, so nothing is written. Correct.
- **`Share`, the share already holds the same manifest, signature and lym** → it returns true and writes nothing. Correct.
- **`Share`, the share holds the same signature but a different lym** → it rewrites the share. Correct.
- **`Share`, signature missing after a crash part way through a write** → `ReadRelease` returns found=false (`lymrelease/release.go:33`), so it rewrites. Correct.
- **`Share`, the installed lym is replaced between `fileHashesTo` and `copyShared`** → the share gets the new lym beside the old manifest. See F1. Not correct.
- **`writeShare`, any copy fails** → the signature was removed first, so the share holds no release and the next sync rewrites it. Correct.
- **`copyShared`, rename fails** → the deferred Remove deletes the temp file and the error is returned. Correct.
- **`shareRelease`, `Release.Lym` empty or share path empty** → returns false. Correct.
- **`shareRelease`, error twice in a row** → Warn, then Debug; it resets on success. Correct.
- **`RunPeerService`, `SyncPolicy` fails** → the share still runs. Correct.
- **`runPeerServiceMode`, test mode** → `FarmUser` returns false, so nothing is shared. Correct.
- **`followRelease`, share directory missing** → the watch fails at Debug and the timer retries. Correct.
- **`followRelease`, events channel closed** → `events` is set to nil and the timer carries on. This is unchanged behaviour. Correct.
- **`followRelease`, ctx done** → returns. Correct.
- **`followShared`, `takeShared` returns true** → it keeps following. Correct, since a restart ends the process.
- **`takeShared`, update pending or farm draining** → returns false. Correct.
- **`takeShared`, no pin** → `sharedOffer` returns none. Correct.
- **`takeShared`, shared serial equal to the stored serial** → `storedAbove` makes `stored &gt;= serial`, so it returns none and does not loop after a store. Correct.
- **`takeShared`, serial not above the running or pending serial, or build refused** → `pushRefusal` refuses it. Correct.
- **`takeShared`, plugin tar fails its tree hash** → the staged tar is discarded and a Warn logged. Correct per call, but see F2.
- **`takeShared`, lym equals `BuildID`, store succeeds** → stored, spool discarded, true. Correct.
- **`takeShared`, lym equals `BuildID`, store fails** → Warn and false. It retries next tick. Correct.
- **`takeShared`, other lym, SHA mismatch** → the staged lym and tar are removed. Correct per call, but see F2.
- **`takeShared`, update path, a push begins between `busy()` and the lock** → the re-check under `u.mu` discards both staged files. Correct.
- **`takeShared`, update path** → p has nil `conn` and `file`, `whole` is closed, and `holdForUpdate` and `await` run as in `begin` (`update.go:258-262`). Correct.
- **`await`, shared update with a failed probe** → `swap` records the build and serial as refused, `giveUp` logs instead of calling `refuseRuns`, and `closeAt` is skipped because conn is nil. Correct.
- **`await`, shared update whose rename or store fails** → `retryAt` is set and conn is nil, so it is skipped. The next tick retries. Correct.
- **`giveUp`, shared update** → `p.file.Close()` on a nil `*os.File` returns ErrInvalid without panicking, `p.path` is removed, and `release.discard` closes a nil tar safely. Correct.
- **`dropUnpinned`, shared pending update** → given up and the conn nil-guarded. Correct.
- **`leave(c)`** → `p.conn == c` is never true for a nil conn. Correct.
- **`begin`, while a shared update is pending** → c is added to `blocked` with the shared message. Correct.
- **`keepsPreviousBinary` refactor** → same expression as before. Correct.
- **`serveStored`** → `followShared` starts only when `OwnUser` is nil and `ReleaseShare` is non-empty. A `-test-root` start clears `ReleaseShare` (`modes.go`). Correct.

**Findings**

- **F1** — severity LOW, class design, `lymnet/lymrelease/share.go:62-75` (`Share` → `writeShare` → `copyShared`).
  - `Share` hashes `machine.Lym` against the manifest, then copies the file by path without hashing the copy.
  - A deploy renames a new lym over that path without taking the install lock: `tools/deploy/doc.go` says it renames, and only `lymrelease.Install` takes `install.lock`. If that rename lands between the two steps, the share holds the old manifest beside the new lym.
  - Every later `Share` then stops at `fileHashesTo(machine.Lym, manifest.LymSHA256)` (`share.go:62`), returns false, and never repairs the share until the machine holds a newer release.
  - Evidence: `share.go:62` checks, `share.go:88` copies.
  - Fix: hash the temp copy in `copyShared` against `manifest.LymSHA256` before the rename, and fail the share when it differs.
- **F2** — severity LOW, class design, `lymnet/farmserve/sharedrelease.go:31-56` (`takeShared`) and `sharedrelease.go:60-63` (`followShared`).
  - A shared release that passes `sharedOffer` but fails a later step is offered again on every tick. Such a step is a plugin tar whose tree hash differs, a lym whose SHA-256 differs (for example F1's state), or a copy that fails.
  - Each tick copies the plugin tar (up to 512 MiB), unpacks it to check the tree hash, and logs a Warn. The timer backs off only to a minute, so this repeats every minute for as long as the share stays.
  - Nothing remembers the failed serial and nothing limits the warning to once per episode. `shareRelease` on the writer side does limit its warning that way.
  - Evidence: `sharedrelease.go:44-46` and `:58-61` Warn and return false; `installedrelease.go` `followRelease` retries at most a minute apart.
  - Fix: remember the manifest (serial and build) that failed staging and skip it until the share changes, or log at Warn only once per episode.

No tool calls made beyond one Bash read of four definitions that my context lacked:
- `lymrelease.ReadRelease`, to see how a missing signature is treated.
- `followRelease`'s full body, which the diff showed only in hunks.
- The tail of `begin`, to compare it with `takeShared`'s set-up of the pending update.
- `filelock.Acquire`, to see whether it blocks.

I created no throwaway repository.
