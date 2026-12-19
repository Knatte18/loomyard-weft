```yaml
lens: fix-code-correctness
outcome: reported
```

Task: I checked the correctness of the code and behaviour claims changed for F1 and F2.

**LOW**, `internal/dobbyengine/doc.go:49-50`: "re-execs … once no pass is in flight, holding passes till then" says passes are held until the re-exec, but the code stops holding them at the bound.
- Past `reexecHoldBound`, `holdsPassesForReexec` returns false while the re-exec still waits.
- The next line, "A hold lasts a fixed bound at most", only implies this.
- The fix dropped the old clause "past it passes start again until a moment with none in flight", which stated it outright.

I found no other defects:
- **Behaviour and callers:** the production change is comments only, so no signature or behaviour changed.
- **Test trace:**
  - The first hold starts at T0 and is still held at T0+4m0s.
  - The false tick at T0+4m10s spawns pass 2 and logs "ended after 4m10s".
  - The fresh hold starts at T1 = T0+4m20s and is still held at T1+4m10s.
  - At T1+5m20s it spawns pass 3 and logs the lift line.
- **Red-check:** the parent's run without the zeroing line failed at the fresh-hold assertion.
- **Comment claims:** `BinaryReplaced` has its own `selfexec` watcher (`dobbydeps.go:458`), so the re-exec check cannot use up its first sighting. A further deploy or a failed stat therefore does give the tick a false reading.

Tool calls (no throwaway repositories created):
- `grep` for callers of the replaced check: my context did not show who else samples the watcher.
- `Read` of `internal/selfexec/selfexec.go`: my context only had the review's description of `changedTwice`.
- `grep` of `dobbydeps.go` and `loop.go`: needed to see whether the tick and the re-exec share a watcher.
