---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-scope
    location: lymnet/peerengine/windowssetup.go#renderWindowsSetupScript
    summary: On a WSL farm the RAM root never grows past 16 GB, since step 1 sizes WSL's memory for the least root only, and an own-user WSL machine keeps WSL's default memory, which the slots' share already eats.
    fix: "In renderWindowsSetupScript and step 1's PowerShell, size WSL's memory from the host instead of from the least root. Step 1 reads the host's memory as $hostmb=[int64]((Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory/1MB). Do not name it $host, which is a PowerShell automatic variable. It takes $want = the larger of {wslmb} and $hostmb less a Windows reserve. That reserve is a new named constant in lymnet/peerengine/ramroot.go beside machineReserveMB, rendered through a new {windowsreservemb} placeholder. Step 1 raises memory to $want where the setting is lower, and writes memory=<$want in GB, rounded down>. Keep {wslmb} as the floor, so a set size still gets the memory it needs. Update the step 1 rem lines to name the host-based target. Update docs/gate-farm.md (the Windows script list, Settings the Windows script leaves alone, RAM root size) to say that WSL's memory follows the host's memory less that reserve. For an own-user machine in WSL, which gets no Windows script, add one sentence to docs/gate-farm.md RAM root size and to the ram-root Long text in internal/peercli/cli.go. It says that WSL's memory, which .wslconfig memory sets and which defaults to half the host's, bounds the root, and that a larger memory there grows it. Extend the Windows-script assertions in lymnet/peerengine/peerengine_test.go TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot with the rendered reserve. Unverified: the exact Windows reserve to choose, which is the fixer's call within the repository's sizing rules."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: lymnet/peerengine/windowssetup.go:113
    summary: Step 3's shell line hard-codes /proc/meminfo, although the same diff declares that path once as netdirs.MemInfoFile, which PATTERN-code-conventions' named-constant rule forbids.
    fix: "In the step 3 line of the Windows script template in lymnet/peerengine/windowssetup.go, replace the literal /proc/meminfo with a {meminfo} placeholder. Add \"{meminfo}\", netdirs.MemInfoFile to the strings.NewReplacer in renderWindowsSetupScript. Add \"meminfo\" to the placeholder list in lymnet/peerengine/peerengine_test.go TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot. The asserted step 3 substring there keeps the rendered /proc/meminfo."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: lymnet/peerengine/windowssetup.go:96
    summary: Step 1 reads a missing memory key, or one the regex does not match (such as a G unit or a decimal), as 0. It then removes that line and writes the smaller need, so WSL can lose a larger default or operator value.
    fix: "In step 1's PowerShell in lymnet/peerengine/windowssetup.go, remove or replace a memory line only when the regex matched it and its value is below the target. When a memory line is present that the regex does not match, leave the file's memory line as it is, add no memory line, and Write-Host a line naming the unread value and the memory the farm needs. When the key is missing, count WSL's default, half the host's memory, as the present value. Raise memory only when that value is below the target. Update docs/gate-farm.md Settings the Windows script leaves alone to match."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/peercli/ramroot.go#runRAMRoot
    summary: lym peer ram-root takes any size at or above the least size. An own-user server then remounts a tmpfs larger than the machine's memory, which the kernel allows, so the free-space floor never holds a grant and runs can exhaust memory.
    fix: "In runRAMRoot, after parsing setMB, read the machine's memory with peerengine.SizeRAMRoot(dirs, record, d.threads()). Refuse a setMB above sized.MemoryMB less the memory the slots and the machine's own processes take, which is sized.MemoryMB - peerengine.MemoryNeedMB(0, sized.Slots), with a way forward naming the largest size it takes. Make the one exception a record whose Mode is not peerengine.ModeOwnUser on a machine where d.wsl() reports WSL. There step 1 of the Windows script raises WSL's memory to fit the set size. Update the Long text in internal/peercli/cli.go and the ram-root paragraph in internal/peercli/doc.go to name the upper bound."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: Merge danger calls the door two-way, but the Windows script now deletes or replaces the operator's .wslconfig memory line on the host, which a revert does not restore. Changing WSL's memory also reaches every distribution on the host, not the farm alone.
    fix: "In _lym/landing/summary.md, set the Merge danger section's line to **Door:** one-way and the blast radius line to **Blast radius:** machine. Add one sentence under Design decisions or What changes naming that the script rewrites the host's .wslconfig memory, which a revert leaves rewritten."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/peerengine/windowssetup.go:144
    summary: "When df fails in step 9, the pipeline's status escapes set -e. The record is then written as \"ram_root_mb\":} (invalid JSON), and every later LackingRootSteps call, and with it lym peer start and every peer verb's note, fails with a parse error instead of naming the script."
    fix: "In step 9's sh -c line in lymnet/peerengine/windowssetup.go, right after the r=$(...) assignment, add: case $r in ''|*[!0-9]*) echo cannot read the size of {ramroot} >&2; exit 1;; esac; so a size that is not a number fails the step and no record is written. Add the new substring to the Windows-script assertions in lymnet/peerengine/peerengine_test.go."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/peerengine/start.go#ramRootSizeReason
    summary: ramRootSizeReason demands exact equality. A shift of a few MB in WSL's MemTotal, as after a WSL kernel update, names the Windows script as lacking and asks for an administrator rerun, though the root needs no real change.
    fix: "In ramRootSizeReason, return \"\" when the recorded and the computed sizes differ by no more than a small tolerance. Make it a new named constant in lymnet/peerengine/ramroot.go, such as ramRootSizeToleranceMB = 256, with its doc saying why. Compare the absolute difference against it. Add a row to TheWindowsScriptLacksWhileItsRAMRootDiffersInSize in lymnet/peerengine/start_test.go where the recorded size is within the tolerance and nothing is lacking. Update the LackingRootSteps doc comment and the lymnet/peerengine/doc.go line to say a difference within the tolerance does not count."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/peercli/doc.go:40
    summary: The doc line naming the verbs that name the root steps a machine lags in leaves out ram-root, which now adds such a note after a change.
    fix: "In internal/peercli/doc.go line 40, change \"`approve`, `keep-off` and `serve on|off` name the root steps\" to \"`approve`, `keep-off`, `serve on|off` and `ram-root` name the root steps\"."
  - id: F9
    severity: LOW
    class: scope
    origin: handler
    location: internal/gatecli/farm_test.go:471
    summary: The ram_root object farmStatusOf adds to lym gate status, the Goal's Done-when output, is asserted by no test.
    fix: "In the table test around internal/gatecli/farm_test.go:471 that calls farmStatusOf, give one existing row's record a Queue with RAMRootMB 32768 and RAMRootFreeMB 9000. Assert got[\"ram_root\"] equals map[string]any{\"size_mb\": int64(32768), \"free_mb\": int64(9000)}. Assert that a row whose Queue has RAMRootMB 0 holds no ram_root key. Unverified: the exact name of the row field that holds the farmlisten.State. The call reads tt.record."
  - id: F10
    severity: LOW
    class: decision
    origin: handler
    location: internal/peercli/ramroot.go#runRAMRoot
    summary: The set form of ram-root changes how much of the machine's memory the farm takes, yet it refuses neither in a tent nor under a strand, unlike slots, which also changes the farm's capacity.
    fix: "Choose one. (a) Have the set form, when size != \"\", call refuseGrant(d) first and return its refusal through outputErr. Then move ram-root in internal/peercli/doc.go from the list of verbs that refuse neither to the paragraph of the verbs that refuse. (b) Keep it as it is, and add a sentence to internal/peercli/doc.go saying why a size change is not the operator's alone to decide."
  - id: F11
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: lymnet/farmserve/ramroot.go#fitSize
    summary: warnUnfit's memory of the last unfit size is never cleared after a successful remount, so a later failure at that same size is not logged again.
    fix: "In fitSize, after resizeTmpfs succeeds, lock r.mu and set r.unfitWarned = false before logging the remount line."
  - id: F12
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: lymnet/farmserve/scheduler_test.go:17
    summary: The fakeRoot doc still names only the free space and caches the test sets, though the diff adds the size field.
    fix: "In lymnet/farmserve/scheduler_test.go:17, change the doc line to: // fakeRoot is a RAM root gauge whose free space, size and caches the test sets."
  - id: F13
    severity: NIT
    class: consistency
    origin: handler
    location: internal/peercli/ramroot.go#runRAMRoot
    summary: New doc comments lean on other named symbols against scribe's self-contained rule. They are runRAMRoot (peerengine.FarmRAMRootLeastMB, ramRootAuto), RAMRootSlots (DefaultSlots) and ramRootSizeReason (Dirs.MemInfo).
    fix: "Reword them to state the behavior. In internal/peercli/ramroot.go runRAMRoot, write \"the word auto drops a recorded one\" and \"It refuses a size under the least RAM root size\". In lymnet/peerengine/ramroot.go RAMRootSlots, write \"or two per 16 threads, and at least one, while the record approves no peer\". In lymnet/peerengine/start.go ramRootSizeReason, write \"and when no memory file is set\"."
---

The diff sizes the RAM root from `MemTotal`, adds the `ram-root` override, and remounts an own-user root before each grant weighing.
It also has the Windows script size, remount and record a WSL root, and it puts the root's size and free space in the queue report and `lym gate status`.
The own-user native Linux path does what the Goal asks.
The WSL path, which is the Goal's motivating machine, still ends at 16 GB, and that is the blocking design defect.

### [BLOCKING] A WSL farm's RAM root stays at the least size
**Location:** `lymnet/peerengine/windowssetup.go#renderWindowsSetupScript`
**Issue:** `rootMB := RAMRootMB(0, steps.Slots, steps.RAMRootMB)` is the least root, or the set size, and `needMB := MemoryNeedMB(rootMB, steps.Slots)` is the memory step 1 writes as `memory=`.
Step 3 then computes `MemTotal/1024 - {runsmb}`.
`MemTotal` is below the configured memory, so the result falls under `{least}` and clamps to 16384.
On septim (64 GB, 12 slots, no `memory` key), the script writes `memory=44GB` and the root stays 16 GB.
An own-user WSL machine gets no Windows script, keeps WSL's default memory of half the host (32 GB), and computes 32768 - 28672, so its root clamps to 16384 too.
Unless the operator raises `.wslconfig` by hand or sets `ram-root`, the Goal's Done-when case, a machine with more memory mounting a larger root, does not hold on WSL.

### [BLOCKING] `/proc/meminfo` repeated as a literal in the Windows script
**Location:** `lymnet/peerengine/windowssetup.go:113`
**Issue:** The diff adds `netdirs.MemInfoFile` and reads it through `UserDirs`, but step 3's `awk '/^MemTotal:/ {print $2}' /proc/meminfo` repeats the path.
The repository's named-constant rule allows no such repeat.

### [MEDIUM] Step 1 can lower WSL's memory
**Location:** `lymnet/peerengine/windowssetup.go:96`
**Issue:** The regex `(?mi)^[ \t]*memory[ \t]*=[ \t]*(\d+)[ \t]*(GB|MB)[ \t]*\r?$` reads any value outside its shape as `$have=0`.
Then `$t -replace '(?mi)^[ \t]*memory[ \t]*=.*\n?',''` removes every memory line, and the smaller need is written.
A missing key also counts as 0, although WSL then has half the host's memory.
On a 64 GB host with 4 slots, the script writes `memory=28GB` where WSL had 32 GB.

### [MEDIUM] No upper bound on the set size
**Location:** `internal/peercli/ramroot.go#runRAMRoot`
**Issue:** The only check is `setMB < peerengine.FarmRAMRootLeastMB`.
`fitSize` then calls `resizeTmpfs` with that size, and a tmpfs may be larger than RAM.
The 4096 MB floor then reads free space the machine does not have, and a run can push the machine out of memory.

### [MEDIUM] Merge danger understates the door
**Location:** `_lym/landing/summary.md`
**Issue:** Step 1 deletes the operator's `memory` line in `.wslconfig` and writes another, and step 3 rewrites `/etc/fstab`.
A revert of this code leaves both edits on the host, so the change deletes data and is no two-way door.
WSL's memory bounds every distribution on that Windows host, which is more than the farm.

### [LOW] An unreadable size in step 9 writes an invalid record
**Location:** `lymnet/peerengine/windowssetup.go:144`
**Issue:** In `r=$(df -m --output=size ... | tail -n 1 | tr -d ' ')`, the assignment takes the status of `tr`.
A failing `df` leaves `r` empty, and `printf` writes `"ram_root_mb":}`.
`readSetupRecord` then returns its parse error, and `LackingRootSteps` fails for every verb that reads it.

### [LOW] Exact size equality names the script lacking on any drift
**Location:** `lymnet/peerengine/start.go#ramRootSizeReason`
**Issue:** After a successful run, the recorded size (`df -m` of a tmpfs of `s` MB, which is `s`) equals the computed size as long as `MemTotal`, the record's slots and the set size are unchanged.
A slot or set-size change names the script correctly, and `lym peer start` rewrites it with the new slots, so the loop the notes lead to ends.
A shift of `MemTotal` by any amount, such as after a WSL kernel update, also names it and asks for an administrator rerun that changes nothing material.

### [LOW] Peer doc line omits ram-root
**Location:** `internal/peercli/doc.go:40`
**Issue:** `ram-root`'s note comes from `setupNote` and names the root steps with `start` as the way forward, but the doc line naming such verbs does not list it.

### [LOW] `ram_root` status output untested
**Location:** `internal/gatecli/farm_test.go:471`
**Issue:** The `farmStatusOf` table test asserts slots, holders, queue, others and forward, but not the new `ram_root` object.
The scheduler test pins the queue report's fields, but nothing pins the status shape the Goal names.

### [LOW] ram-root's tent and strand stance is undecided
**Location:** `internal/peercli/ramroot.go#runRAMRoot`
**Issue:** The doc lists `ram-root` among the verbs that "grant nothing and refuse neither".
Its set form raises the farm's memory take and remounts a live root, a capacity change of the same weight as `slots`, which refuses under `--yes`.
Which way it goes is the author's call.

### [NIT] Unfit-size warning memory survives a success
**Location:** `lymnet/farmserve/ramroot.go#fitSize`
**Issue:** `unfitWarned` and `unfitMB` are set by `warnUnfit` and never cleared, so after the sequence of a failure at A, a success, then a failure at A again, the third is silent.

### [NIT] fakeRoot doc stale
**Location:** `lymnet/farmserve/scheduler_test.go:17`
**Issue:** The doc does not name the `size` field the diff adds.

### [NIT] Doc comments name other symbols
**Location:** `internal/peercli/ramroot.go#runRAMRoot`
**Issue:** scribe's self-contained rule allows no cross-symbol references in a doc comment.
The `runRAMRoot`, `RAMRootSlots` and `ramRootSizeReason` docs each lean on another identifier.

## Focus verdicts

- `ramRootSizeReason` against steps 3 and 9: equal after a successful run while memory, slots and set size hold, since step 3 and the check share the formula and `df -m` of an `s` MB tmpfs reads `s`. They differ on a `MemTotal` shift (F7). A failed `df` breaks the record (F6).
- Notes naming the Windows script: approve, slots and revoke reach `setupNote` and `startWayForward`, and `lym peer start` rewrites the script with the record's current slots and set size, so running it leaves nothing lacking.
- Step 1's `memory` handling: F3. The raised value yields only the least root (F1).
- The quoting in steps 3 and 9: `|`, `^`, `>` and `$(( ))` sit inside the batch line's double quotes. `%%s` becomes `%s`, and no other `%` appears. The `sed -i '\| /srv/lf |d'` and the append are idempotent across reruns, and a tmpfs remount while in use is allowed. A shrink below the held size fails under `set -e`, which leaves the record unwritten and the script still named.
- `fitSize`, `warnUnfit` and `resizeTmpfs`: `pressure` runs `fitSize` before every grant weighing that reads the root. The remount passes `MS_NOSUID|MS_NODEV` as the own-user mount had, and the kernel keeps atime and the other tmpfs options. Repeated failures are logged once per size (F11), and `report` reads `statfs` live, so the size it reports is current.
- Each mode: own-user native Linux is sized and remounted. Own-user WSL and farm-user WSL stay at 16 GB (F1). A test server and other non-own-user mounts take the least size in `serveOptions`, as the summary says. Farm-user outside WSL has no root mount of the script's.
- Test coverage: the sizing rules, the record write, `LackingRootSteps`, the queue report fields and the rendered script substrings are tested. `fitSize` and the `ram-root` verb are not, and the change description names both under Check by hand. The `ram_root` status is not tested either (F9). The edited farmserve and farmwire tests still check what they say, with tighter strings.
- `ram-root` and the operator verb rules: F10. A size larger than memory: F4.

## Rejected

- Step 3 rewrites the fstab line before a remount that may fail (lens:code-correctness, LOW). The disagreement is self-healing: no record is written, so the script stays named, and after a restart the empty root mounts from the fstab line at the new size, which the next run then records.
