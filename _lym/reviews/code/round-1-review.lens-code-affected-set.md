```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each thing the diff changes, I looked for every caller, reader, test, doc and rule that depends on it, and checked that each one is still right.

**Per change, the dependent set and whether it is covered**

1. **`farmMachine` record shape** (`ssh` and `key` added, per-hub `keys` now optional) at `internal/gatecli/farmmachine.go:32-42`.
   - Readers: `listsHub` and `requestPairedBarRefreshes` (both now read `Packages`), `FarmMachines` → `internal/viewcli/farm.go:34,57`, `pairedFarmDestination`, `machineSetupKeys`. All covered.
   - Test fixture `writeFarmMachineRecord` (`farmthrottle_test.go:22-34`) sets `Packages` as well as `Keys`, so it still lists hubs. Covered.
   - Older builds reading the new shape: `state.UpdateJSON` keeps unknown keys (`internal/state/state.go:80`, PATTERN-tolerant-records). The summary's Merge danger names the older-build effect. Covered.
   - `lymdirs` doc on `FarmMachineRecordName` (`dirs.go:475-476`) and `lymdirs/doc.go:29`. Covered.
   - `docs/gate-farm.md` describes the record and script as authorizing each hub's key (lines 64, 117-119). **Not covered: finding 1.**
2. **`writeFarmMachineSetup` signature** (new `destination` parameter). Callers: `pair.go:287` and `farm_test.go:708,765,793`. Covered.
3. **`pair` without `--ssh` takes the recorded destination**, and the refusal text changed.
   - The asserting test `pair_integration_linux_test.go:755` is updated.
   - Docs: `farmdoc.go` and the `pair` Long help are updated. `docs/gate-farm.md:110-113` still says a second hub pairs by running `lym gate farm pair` from that hub, with no word of the no-`--ssh` path. Part of finding 1.
   - `docs/hub-view.md:233` ("shows the `lym gate farm pair` command that pairs it") stays true.
4. **Gate call joins in the background** (`MayJoinFarm`, `JoinDue`, `joinFarmInBackground`, `run.go:234`).
   - Docs: `farmdoc.go` and `farmcore/doc.go` are updated; `docs/gate-farm.md` is not. It says a hub pairs only through the verb and names only `start.log` as the background log (line 106), never `join.log`. Part of finding 1.
   - Test: the farm listener integration test pins the stamp so no background join runs. Covered.
   - `docs/hub-view.md:230` ("the next `lym gate test` starts its listener") is unaffected.
5. **New `lymdirs` constants** `FarmJoinStampName` and `FarmJoinLogName`. Both are named only by `lymdirs`, so PATTERN-lym-files holds. Covered.
6. **`pair` Long help shortened** (reboot rerun, slot-count detail, "not answering yet", toolchain note dropped). No test asserts the dropped lines. `farmdoc.go` and `gatecli/doc.go` still carry the toolchain and slot text. The commit message gives the reason (the Long cap). Covered.
7. **`gatecli/doc.go` pairing paragraph.** Two sentences were inserted between "`lym gate farm pair` writes the farm machine's setup script, …" and "It does every step there that needs root". The "It" now follows a sentence about a hub, so its referent no longer reads as the setup script. **Finding 2.**
8. **Declared PATTERN changes:** none are declared, and the range does not touch `PATTERN.md` or `pattern/`. Nothing to raise.
9. **Commit messages and departures:** no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers; none are needed. The `NoPublicKey` row removed from `TestWriteFarmMachineSetup` is still held by the direct `machineSetupKeys` refusal assertion in `farm_test.go:781`. Nothing to raise.

**Findings**

1. **MEDIUM, consistency.** `docs/gate-farm.md` (lines 64, 106, 110-119) still describes per-hub pairing, and the diff leaves it unchanged.
   - It says the script "authorizes each public key the paired hubs' `ssh` offers" (line 64).
   - It says "Pairing a second hub on the same machine … runs `lym gate farm pair` from that hub" (line 110).
   - It says "The script authorizes the key each hub offered at its last pairing. After replacing a key, run `lym gate farm pair` from every paired hub before the script runs again" (lines 117-119).
   - It does not mention the no-`--ssh` pair, the background join on a gate call, or `join.log`.
   - The code now keeps one key for the machine, takes the destination from the record, and joins hubs automatically. This is the repository's operator doc for the changed behaviour, so it belongs in the same diff.
   - Evidence: `docs/gate-farm.md:64,106,110-119` against `farmmachine.go:119` and `farmssh.go:709-737`.
2. **LOW, consistency.** In `internal/gatecli/doc.go`, the "# Farm pairing" section (the lines after the inserted "A hub that names no farm machine takes the one this machine is paired with, …"), the sentence "It does every step there that needs root: OS packages, the farm user, …" now follows sentences about hubs and pairings. Its subject no longer reads as the setup script. Evidence: the diff `002-internal-gatecli.diff:9-11`, and the doc.go span read in the manifest.

**Tool calls**
1. grep for stale per-hub wording and `FarmMachines`/`PairedWithHub` readers: the manifest held no search outside the diff for these.
2. grep for the docs and PATTERN entries that describe farm pairing: the docs were not in the manifest.
3. grep of `docs/gate-farm.md` and `docs/hub-view.md` for pairing lines: to find the stale spans.
4. read of `docs/gate-farm.md` lines 15-40, 58-70, 104-140, plus a diffstat over docs and pattern: to quote the stale text and confirm the diff leaves it alone.
5. grep of `viewcli/farm.go` for the pair command, `docs/hub-view.md:230-237`, and tests asserting the dropped Long-help lines: to settle whether those dependents are affected.

No throwaway repository was created.
