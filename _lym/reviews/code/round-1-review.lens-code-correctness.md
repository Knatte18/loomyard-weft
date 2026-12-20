```yaml
lens: code-correctness
outcome: reported
```

**Per function / branch — case run — verdict**
- `peerengine.RAMRootMB`: (65536,12,0)→36864; (32768,12,0)→16384; (0,4,0)→16384; override 8192→16384; override 10^9→10^9. Correct as written; unbounded override is finding 3.
- `MemoryNeedMB`/`runsMemoryMB`: slots 4, root 16384 → 28672. Correct.
- `MachineMemoryMB`: missing file → error; line without `kB` → skipped then "no MemTotal" error; non-number → error. Correct.
- `SizeRAMRoot`: pool 0, threads 32 → slots 4. Correct.
- `SetRAMRoot(0)` via `auto`: drops. Correct.
- `runRAMRoot`: "abc"/"100" refused; "+20000" accepted (harmless); "999999999" accepted (finding 3); `setupNote` only after change. Correct apart from no upper bound.
- `ramRootSizeReason`: MemInfo empty → ""; meminfo read error → aborts `LackingRootSteps` (and every peer verb's note) with the error — acceptable; recorded == computed on unchanged VM; 1 MB MemTotal drift → lacking (finding 5).
- Step 1, no `memory` key: `$have=0` → writes `memory=<need of least root>`, lowering WSL below its default half-of-host (finding 1).
- Step 1, `memory=64G` (unit `G`): no match → `$have=0` → line removed, smaller value written (finding 1).
- Step 1, `memory=48GB` ≥ need: kept. Correct.
- Step 3, `s` 0, MemTotal ≈ 28 GB from need: s = MemTotal/1024 − runsmb < 16384 → 16384 always (finding 2).
- Step 3 rerun shrinking below held: fstab already rewritten, then `mount -o remount` fails, `set -e` exits; fstab and live mount disagree; no record, script stays lacking (finding 6).
- Step 9, `df` fails: `set -e` not tripped by pipeline, `r` empty → `"ram_root_mb":}` record (finding 4).
- `fitSize` wantMB error: logs want=0 once. Correct.
- `fitSize` size equal: no-op. Correct.
- `fitSize` resize error: logged once per size; later success does not reset `unfitMB` (finding 7).
- `resizeTmpfs`: flags match MountOwnUser mount; atime preserved on remount. Correct.
- `ramRoot.pressure`: fit → free → size; errors returned. Correct.
- `scheduler.weigh` free ok, size err → `noRootRefusal`. Correct.
- `scheduler.report` with `noRoot`: both fail → fields omitted. Correct.
- `ownUserOptions` size reader error → server start fails (new failure mode; acceptable).
- `farmStatusOf` RAMRootMB 0 → omitted. Correct.

**Findings**

1. MEDIUM — design — `lymnet/peerengine/windowssetup.go:96` (step 1 PowerShell). A missing `memory` key, or one in a unit the regex does not match (`G`, `M`, `T`, decimal), counts as `$have=0`, so the script sets `memory` to the least-root need even when WSL's default (half the host's RAM) or the operator's value is larger; on a 64 GB host with 4 slots WSL drops from 32 GB to 28 GB. Evidence: regex `(\d+)[ \t]*(GB|MB)` and `if ($have -lt {wslmb}) { $t=$t -replace '(?mi)^[ \t]*memory[ \t]*=.*\n?','' }`.

2. BLOCKING — design — `lymnet/peerengine/windowssetup.go:187-191` with step 3 (line 113). Step 1 sizes WSL memory for the least root only; MemTotal is always somewhat below configured memory, so step 3's s = MemTotal − runsmb < 16384 and clamps to 16384. A WSL farm-user machine that keeps the script's memory never mounts a larger root — the Goal's "Done when" case — and the root plus slots slightly exceeds WSL's memory. Evidence: `rootMB := RAMRootMB(0, steps.Slots, steps.RAMRootMB)`; `needMB := MemoryNeedMB(rootMB, ...)`; step 3 arithmetic.

3. MEDIUM — design — `internal/peercli/ramroot.go:36-41`. No upper bound on the set size: a size above the machine's memory is accepted. Own-user `resizeTmpfs` mounts a tmpfs larger than RAM (the kernel allows it), so the 4096 MB free floor never holds and runs can exhaust memory; in WSL step 1 writes `memory=<size+runs>GB`, which can exceed the host. Evidence: only check is `setMB < peerengine.FarmRAMRootLeastMB`.

4. LOW — design — `lymnet/peerengine/windowssetup.go:144` (step 9). `r=$(df ... | tail | tr)` does not trip `set -e` when `df` fails; `r` is empty and the record reads `"ram_root_mb":}`, invalid JSON; `readSetupRecord` then returns a parse error, making `LackingRootSteps`/`lym peer start` and every root-step note fail rather than name the script. Evidence: `setuprecord.go:79-81`.

5. LOW — design — `lymnet/peerengine/start.go:220-234`. `ramRootSizeReason` demands exact equality; a single-MB MemTotal drift (e.g. after a WSL kernel update) names the Windows script lacking and demands an administrator rerun with no real need; `df -m` rounding up could also differ by 1 MB from the computed size.

6. LOW — design — `lymnet/peerengine/windowssetup.go:113` (step 3). The fstab line is rewritten before the remount; a failed remount (shrink below held) leaves fstab at the new size and the live root at the old.

7. NIT — design — `lymnet/farmserve/ramroot.go:160-169`. `warnUnfit` keeps `unfitMB` after a later successful resize, so a later failure at the same size is not logged again.

Tool calls: none (all cases run from inherited context). No throwaway repository created.
