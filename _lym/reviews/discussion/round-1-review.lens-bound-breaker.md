```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens. I attacked each bound, guard and claim the decision record states.

**Claims attacked**
1. Goal and Constraints: the listener's update and the start script are the only two paths that swap the farm's server. **Broken** (F2, F4).
2. D5: the start script no longer replaces a server that runs a release. **Broken** for start scripts that a pre-change `lym` writes (F2).
3. D5: the old-frames migration converges once the farm restarts on the release. **Held**, after the restart. A new farm refuses an old listener's `UpdateRequest`.
4. D6: a step that dies part way leaves a differing hash, so the next offer installs again. **Held.**
5. D6: the install repeats only when a hash differs, and two listeners on one machine install once. **Broken**: a skipped or unmatched plugin tree differs at every offer (F1).
6. D6: the listener runs outside every tent and can write the install directory and the plugin cache. **Held** (`startFarmListener` refuses in a tent).
7. D6: `selfexec` restarts long-lived processes and the listener drains. **Held**: watchers compare the file identity at `os.Executable`, and the listener drains on `Replaced()`. The same mechanism makes F1 a restart storm.
8. D4 bound: the pin guards against an accidental swap and an unpinned key, and the farm offers only the release it runs. **Broken** for the rollback to `lymfarm.previous` (F4).
9. D4/D3: only `--repin` replaces the pin, and the pin travels only over `farmwire`. **Broken or unbounded** (F3).
10. D3 bound: the pin is the whole trust root, and a machine with a key trusts its own key. **Broken**: any machine can become a second signer (F5).
11. D1: a clock set back still yields a higher serial. **Held** while the release directory survives. **Broken** once the deploy machine's release directory is lost and the clock is behind (F6).
12. D6/D3: refused serials last until the pin changes or a higher serial arrives. **Held.**
13. D2: a statically linked `lym` runs whatever the C library. **Partly held**: no production package imports `os/user`. The evidence never reaches the cgo tree-sitter path (F7).
14. D7: a listener draining for the replaced binary does not hold the release back. **Held as worded**, but the replacing start waits for any listener with active runs, so the deploy blocks for that long.

**Findings**

**F1 — BLOCKING, design, D6 (`decision-record.md:115-133`).**
A plugin that is not installed, or whose cache tree cannot match the tar hash, makes every offer reinstall and restart every `lym` process, without end.
- D6 step 2 skips a plugin that is not installed.
- The install condition fires whenever the plugin tree differs from the manifest's tar hash.
- On a receiver where `ly` is not installed at `1.0.0`, or whose cache tree does not re-tar to the same bytes (order, mode, mtime, symlinks), the tree differs forever.
- Each offer renames `lym` again. That gives a new inode and mtime even for the same bytes, so every `selfexec` watcher sees a changed identity and re-execs or exits (`internal/selfexec/selfexec.go:114-132`).
- The listener drains, the next gate call starts a listener, the farm offers again, and the cycle repeats.
- The record never says how an installed tree is hashed against the tar.

Evidence: `tools/deploy/main.go:292-297` skips uninstalled plugins; `mirrorFiles` (`tools/deploy/main.go:315-333`) writes modes from the source and verbatim symlinks.

Fix: define how the installed tree is compared (for example, against a recorded install marker), exclude skipped plugins from the condition, and skip renaming a binary whose bytes already match.

**F2 — BLOCKING, design, D5 and the root-cause Constraint (`decision-record.md:104-108,156-158`).**
A hub still on a pre-change build keeps swapping the farm through its own start script.
- The start script lives per hub on the farm (`start-<hub>`). Each hub's own `lym` renders and rewrites it at every start (`internal/gatecli/farmssh.go:312-316`, `internal/gatecli/pair.go:822-844`).
- A pre-change hub's gate calls start the farm on their own while no farm is connected (`docs/gate-farm.md:87-88`; `internal/gatecli/farmssh.go:596`).
- Its old script fetches its own build whenever the installed server differs and none runs (`internal/gatecli/pair.go:735-745`).
- After a farm reboot, that hub can win the start and put a non-release build in place.
- The new start-script rule in D5 binds only scripts that a post-change `lym` writes.
- D5's rule "the farm refuses an update that is not a verified release" covers update frames only. A pre-change script never sends any; it fetches over bootstrap.

Fix: state this path and its bound. Either the new `lymfarm` refuses to serve when it starts from a non-release binary while a release is stored, or the record states that alternation continues until every paired machine has taken the hand step.

**F3 — MEDIUM, design, D4 `--repin` (`decision-record.md:81,161`).**
The record never says how `--repin` carries the key or what it lets through.
- `lym gate farm start` reaches the farm only through the SSH start program and the pairing on stdin (`internal/gatecli/farmssh.go:480-486`).
- The Constraint says the pin travels only over `farmwire`.
- So `--repin` either puts the key in the pairing, against the Constraint, or arms the farm to take the next connected listener's key. That opens a window in which any token-holding hub's listener sets the pin.
- Nothing says what happens to the stored release, the serials or the update record under a new pin.

Fix: name the carrier and the bound, and say what a repin does to the stored release and the records.

**F4 — MEDIUM, design, D4/D5 vs. Scope "an end to every swap to a build that is no verified release" (`decision-record.md:24,91,105`).**
The rollback path and the start script's fallback put the farm back on a non-release build.
- `restorePrevious` renames `lymfarm.previous` back into place (`internal/farmserve/update.go:482-495`).
- The start script also runs `$previous` when the installed server fails its probe (`internal/gatecli/pair.go:756-760`).
- `lymfarm.previous` may be the pre-migration, non-release build: it is kept until the swapped server's first connection (`internal/farmserve/update.go:366-378`).
- The farm then serves a build that is no release. D4 drops the refused release, so every linked hub is mismatched and down until the next deploy.

Fix: state this bound, or keep only a release as previous once the farm holds one.

**F5 — MEDIUM, design, D3 (`decision-record.md:66-72`) vs. Goal "Neve the one source" (line 14).**
Any machine can become a second release signer.
- `lym machine release key` creates a key on any machine and has no guard beyond the tent refusal.
- A machine with a key "trusts its own public key without a pin", and its production deploys sign releases (D1).
- Run by mistake on OSL46, it makes OSL46 a second signer whose time-based serials compete with Neve's.
- If OSL46's listener reaches a fresh farm first, the farm pins OSL46's key and refuses Neve's hubs.
- The record never says which key a machine trusts when it holds both a key and a pin.

Fix: state the precedence between key and pin, and bound which machine may create a key, or say this is accepted.

**F6 — LOW, design, D1 serial (`decision-record.md:42`; `support-log.md:61`).**
"A clock set back still yields a higher serial" holds only while the deploy machine's release directory survives.
- The rejected alternative cites losing Neve's state dir as the reason for using time.
- With that directory lost and the clock behind, the serial falls below the farm's running release and below each receiver's installed one.
- Both refuse it, with no way forward in the record.

Fix: name the way forward, for example seeding the serial from the farm's Hello.

**F7 — LOW, design, D2 evidence (`decision-record.md:60-61`).**
The evidence never reaches the code the static link changes.
- `--help` and `machine --help` never run the cgo tree-sitter parse, which is the only reason `lym` keeps cgo.
- The claim "runs whatever its C library" rests on a run on the builder's own glibc.

Fix: run a quarry parse with the static binary, ideally on a machine with another C library, and record the result.

**Tool calls**
- Grep of `lymdirs`/`machinename` for `machine.json`, and of `gatecli` for the callers of `startFarmOverSSH`: to confirm where the pin file would sit and the gate call's automatic start path, which the manifest lacked.
- Read of `internal/gatecli/farmssh.go:575-600`: the automatic start's entry point, to confirm a pre-change hub's start path (F2).

I created no throwaway repositories.
