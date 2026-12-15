---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmmachine.go#pairedFarmDestination
    summary: A farm machine record no hub is paired with any more still counts as paired, so after any move to another farm machine every background join and every pair without --ssh are refused for good, and the refusal's way forward does not clear it
    fix: "In pairedFarmDestination (internal/gatecli/farmmachine.go), count a record's SSH only when the record lists at least one hub, that is `record.SSH != \"\" && len(record.Packages) > 0`; every pairing writes Packages[hubPath] (writeFarmMachineSetup) and records from older builds hold Packages too, so this reads only states a writer produces. Update the doc comment of pairedFarmDestination and the farmdoc.go line \"It refuses when no record, or more than one, keeps a destination.\" to say a record counts only while it lists a paired hub. In TestWriteFarmMachineSetup (internal/gatecli/farm_test.go), the assertion after the re-pair to septim must change: the fe80 record then lists no hub, so pairedFarmDestination returns otherDestination; keep the two-machines refusal covered by first pairing a still-existing hub with the fe80 machine (re-create hubB or add a hubC directory) before asserting the \"2 farm machines are paired with this machine\" refusal. Unverified: that the changed test fails once the len(record.Packages) check is removed."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:104
    summary: docs/gate-farm.md still describes per-hub pairing (each hub's key authorized, re-pair every hub after a key change, a second hub pairs only by running pair) and never mentions pair without --ssh, the background join or join.log
    fix: "Rewrite docs/gate-farm.md to match the code: line 64 (the setup script authorizes this machine's one public key, plus any per-hub key an older record still holds); lines 104-119 (a second hub on the machine needs no operator step: `lym gate farm pair` with no --ssh and an empty gate.farm.ssh takes the destination of the one farm machine whose record lists a paired hub, and a gate call in a hub with gate.farm.enabled true and gate.farm.listen empty runs that pairing detached at most once per farmcore.JoinRetry, logging to .lym/farm/join.log beside start.log); replace \"The script authorizes the key each hub offered at its last pairing. After replacing a key, run `lym gate farm pair` from every paired hub ...\" with: a pairing records this machine's current key, which replaces the one the record held; and state that a hub moving to another farm machine leaves this machine's key authorized on the first."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-correctness
    location: internal/gatecli/farmssh.go#joinFarmInBackground
    summary: A background join for a hub whose packages the farm machine lacks rewrites the setup script and still starts the farm, but the one notice that the script must run again on the farm machine goes only to join.log, so the operator never sees it
    fix: "Choose one. (a) Accept it: state in farmdoc.go's join paragraph and in docs/gate-farm.md that a background pairing's lacking-package notice is written only to the farm directory's join log, and that the operator reads it there. (b) Surface it: have the gate call that finds the hub paired (MayStartListener true) warn while the hub's farm machine lacks one of its packages, for example by pair writing the lacking list into a file lymdirs names in the farm directory and the gate call printing a warning that names the setup script while that file is non-empty; pair clears the file when nothing lacks."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmssh.go#joinFarmInBackground
    summary: The join stamp is read and touched with no lock, so concurrent first gate calls in an unpaired hub each start a detached pair, and the earlier pair can hand the farm a listen address its successor replaced
    fix: "In joinFarmInBackground, take a write lock with internal/lock's lock.AcquireWriteLock on a new lock file in the hub's farm directory, named by a new lymdirs constant (such as FarmJoinLockName = \"join.lock\" beside FarmJoinStampName in internal/lymdirs/dirs.go), after os.MkdirAll(farmDir) and before reading the stamp; read the stamp, decide JoinDue, touch it and start the detached pair under that lock, and release it on return. Move the MkdirAll above the stamp read accordingly."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmmachine.go#pairedFarmDestination
    summary: A record that cannot be read is skipped at Debug level, so when it is the only record the refusal says no farm machine records a destination and its way forward hides the corrupt machine.json to remove
    fix: "In pairedFarmDestination, collect the path of each record state.ReadJSON fails on; when no destination is found and that list is non-empty, return a refusal that names those paths and the way forward to remove each that holds no valid record, then run `lym gate farm pair --ssh <destination>` from the prime; keep the present refusal text for the case with no unreadable record."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/doc.go:397
    summary: The two sentences inserted into the package doc's Farm pairing section leave the following sentence on the root steps reading as if a hub or pairing, not the setup script, does the root steps
    fix: "In internal/gatecli/doc.go's \"# Farm pairing\" section, move the two inserted sentences (\"A pairing holds for every hub on this machine, ...\" and \"A hub that names no farm machine takes the one ...\") to after the sentence ending \"and SSH access for this machine as that user alone, never as root.\", so \"It does every step there that needs root\" follows the sentence about the setup script again."
  - id: F7
    severity: NIT
    class: consistency
    origin: handler
    location: internal/gatecli/farmdoc.go:66
    summary: The toolchain note moved into farmdoc.go repeats the package doc's existing paragraph in doc.go on an unreadable anchor toolchain, so the package doc states it twice
    fix: "Remove the two lines farmdoc.go gained (\"The anchor worktree may hold no readable toolchain of the hub's farm language, such as a Python .venv.\" and \"Pair then says so and names the way forward.\"); internal/gatecli/doc.go's \"# Farm pairing\" section already carries the note, starting \"When this machine's toolchain of the hub's farm language cannot be read in the hub's anchor worktree\"."
---

### [BLOCKING] A farm machine record no hub uses still counts as the machine's pairing

**Location:** `internal/gatecli/farmmachine.go#pairedFarmDestination`

**Issue:** `writeFarmMachineSetup` drops a hub that moves to another farm machine only from the first record's `Packages` and `Keys` (`farmmachine.go:133-136`); the first record keeps its `ssh`.
`pairedFarmDestination` counts every record with a non-empty `SSH` (`farmmachine.go:160-162`), whether or not it lists any hub.
So once any hub on the machine re-pairs with another farm machine, two records keep a destination, and from then on `joinFarmInBackground` sees no paired machine and `lym gate farm pair` without `--ssh` is refused.
The refusal's way forward, `pair --ssh <destination>`, rewrites only the target's record and leaves the other record's `ssh` in place, so following it never clears the refusal; nothing in the code removes a farm machine directory.
The diff's own test pins the defect: `TestWriteFarmMachineSetup` asserts "2 farm machines are paired with this machine" for an fe80 record whose hubs a and b have both left.
This defeats the goal's "every hub on it uses the pairing" on any machine that ever moved farm machines.

### [MEDIUM] docs/gate-farm.md still describes per-hub pairing

**Location:** `docs/gate-farm.md:104`

**Issue:** The operator doc says the setup script "authorizes each public key the paired hubs' `ssh` offers" (line 64), that a second hub pairs by running `lym gate farm pair` from that hub (line 110), and that after a key change the operator must re-run pair from every paired hub because "The script authorizes the key each hub offered at its last pairing" (lines 117-119).
The code now records one key for the machine and replaces it on each pairing (`farmmachine.go:119`), takes the destination from the record, and joins hubs from gate calls (`farmssh.go#joinFarmInBackground`), logging to `join.log`, none of which the doc names.

### [MEDIUM] A background join's lacking-package notice reaches no one

**Location:** `internal/gatecli/farmssh.go#joinFarmInBackground`

**Issue:** The detached pair adds the hub's packages to the record and rewrites the script, probes the farm machine, and when it trusts the key but lacks packages it still starts the farm (`pair.go:315-335`).
The only instruction to run the setup script again goes to the join log (`startDetachedFarmVerb` sends all output there), and the gate calls never surface it, so the hub's farm runs go to a farm machine without its packages.
Whether that is acceptable or must be surfaced is a design choice the goal does not settle.

### [LOW] Concurrent first gate calls each start a pairing

**Location:** `internal/gatecli/farmssh.go#joinFarmInBackground`

**Issue:** The stamp check and touch run with no lock, so gate calls started together in an unpaired hub each start `lym gate farm pair`.
Each pair picks its own free port and writes `gate.farm.listen`; the earlier pair then hands the farm a pairing with its in-memory address (`pair.go:272`, `pair.go:328`), which the later pair's listener replaced.
The background start heals it after its retry span, so the effect is a delayed farm, not lost state.

### [LOW] An unreadable record is misreported as no paired farm machine

**Location:** `internal/gatecli/farmmachine.go#pairedFarmDestination`

**Issue:** A record `state.ReadJSON` fails on is skipped at Debug level (`farmmachine.go:156-159`).
When it is the only record, the refusal says no farm machine records its destination and names `pair --ssh` as the way forward, hiding the corrupt `machine.json`.

### [LOW] The package doc's "It does every step there that needs root" lost its subject

**Location:** `internal/gatecli/doc.go:397`

**Issue:** The two inserted sentences about hubs and pairings sit between the sentence about the setup script and "It does every step there that needs root: OS packages, the farm user, ...", so "It" now reads as the hub or the pairing.

### [NIT] The toolchain note is now stated twice in the package doc

**Location:** `internal/gatecli/farmdoc.go:66`

**Issue:** Commit `119af2a2` moved the pair help's toolchain note into `farmdoc.go`, but `internal/gatecli/doc.go`'s Farm pairing section already holds the same note, so the package doc says it twice.

## Focus verdicts

- Per-machine pairing: the record now keeps `SSH` and one `Key`; no `Keys[hubPath]` lookup remains (`listsHub` and `requestPairedBarRefreshes` read `Packages`), and a hub on a paired machine joins through pair without `--ssh` or its first gate call, subject to F1.
- Packages: each hub adds only its own `farmSetupPackages` under its path; `updateFarmMachine` rewrites under the record's lock and drops only hubs whose path is gone, so one hub's write never drops another's packages. The script installs the union, which the base already did. F3 covers the lacking-package notice.
- Location: the record lives under `standalonestate.UserStateDir` in `lymdirs.FarmMachinesDirName`, resolved the same way from every hub; `farmcore.MayJoinFarm` and `JoinDue` are pure and their table tests match the code.
- Old per-hub records: `Keys` stays authorized beside `Key` until a pairing writes `Key`, `machineSetupKeys` is tested on such a record, and `state` keeps unknown keys for older builds. Records without `ssh` do not enable joining until one pair with `--ssh` runs, which the change description states.
- Tests: the changed tests still assert what their names say. Two hubs sharing a pairing is covered at the record level in `TestWriteFarmMachineSetup`; no test drives a background join end to end, which guards nothing critical, so it is no finding.
- Docs: F2, F6 and F7.

## Rejected

- The scope lens raised no finding; every change traces to a goal point or is forced by one, and the trimmed pair help is forced by the Long-length cap in `cmd/lym/clitree_test.go`.
