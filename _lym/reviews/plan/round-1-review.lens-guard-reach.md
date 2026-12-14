```yaml
lens: guard-reach
outcome: reported
```

I reviewed each guard, refusal and branch the cards add (guard-reach lens), using the code already in context.

**Per guard, reachable or not**

Card 2 (listener):
- Old-farm path: sends the old frames only when the held release's lym differs from the Hello's build. Reachable: a pre-change farm's Hello lacks `Releases`.
- Old-farm path with no release, so `BuildDown` is set. Reachable.
- Report step 1 (mark exists and the machine is linked, so send a `Repin`): reachable. Removing the mark on a Hello whose pin is the key: reachable on reconnect.
- Step 3, push checks (production, serial above running and pending, not refused, pin empty or equal): each reachable. The no-lym-chunks push for the migration is reachable on a farm swapped through the old frames before its migration store.
- Step 4, held serial named refused: reachable, since the farm lists refused serials above running and the held serial is above running.
- Step 5, pin differs: reachable.
- Step 6, `BuildDown` from `buildCause`: reachable. Its exemption ("the farm runs a release this machine trusts and may install") is not decidable at report time; see finding 3.
- Unreadable `FarmBinary`: reachable. A push that fails to send closes the connection: reachable.
- Uses of `Options.Release` (`heldRelease`, `.Production`, `.Lym`): the existing nil guard is not carried over; see finding 2.

Card 3 (farm records):
- `take`: no pin and a non-empty key writes the pin; another key is refused; an empty key changes nothing. All reachable. A frame that does not decode or whose key does not parse is dropped: reachable from a broken peer.
- `repin`: same key changes nothing, another key replaces the pin. Reachable on any token-proven connection.
- `RefuseStoredRelease` with `promote` and a record, or without: reachable.
- `RefuseStoredRelease` finishing a cut-short promotion: reachable only through the start script's refuse mode. `restorePrevious` never reaches it, because it calls the function only when `running` names a stored release. The script reaches it only when the installed probe fails; see finding 6.
- `restorePrevious` with a release, with or without a previous binary, and its failed-write branch: reachable. The card has to move today's early return at `internal/farmserve/update.go:484`, and it says so.
- `keepsPrevious` in `connected`: reachable on swapped starts.

Card 4 (pushed release):
- `requestUpdate` of another build refused: reachable from a pre-change listener. Same build ignored: reachable.
- Push not verifying: reachable only through a race (a repin, or another listener's pin write between the Hello and the push). Another platform: reachable from a listener on another GOOS/GOARCH.
- Serial not above running and pending: reachable through a race with another listener's push. Build or serial in the update record: reachable (a new serial of a refused build).
- "No pin at a push", the fail-loud guard: reachable, but also from states the card does not name; see finding 5.
- Plugin chunk out of order or past the bound, and a tree hash mismatch: reachable from a broken peer.
- Migration store when `LymSHA256` equals the build id: reachable.
- `receive` giving up when the plugin has not arrived: reachable only if `begin` runs before the plugin's last chunk. The card leaves open when `begin` is called; if it is called at the last plugin chunk, this state cannot occur.
- `swap` keeping its own binary as previous only when `running` names a release, and otherwise removing `lymfarm.previous`: the "otherwise" branch is reachable with the server's own binary at `lymfarm.previous`; see finding 4.
- Probe failure recorded through `refuseRelease`: reachable.

Card 5 (offer and fetch):
- Offer when `running` names a release above the held serial: reachable. Skip for a key that differs from the pin: reachable. No running release: reachable after a repin or with no store.
- Fetch of a serial other than the running one, dropped: reachable after a repin drops the store between offer and fetch.

Card 6 (start script):
- Branch on `release_sig` or `previous_sig`: reachable.
- Installed probe passes, so run it; a failure on the machine stops the script: reachable.
- Any other failure, so probe the previous server: reachable. That failure also covers a handshake-version mismatch; see finding 1.
- Refuse through the installed binary, then through the previous one: reachable.
- Neither binary can run the mode, so stop with "free the install directory of whatever blocks the write": reachable, but mostly from states with no blocked write; see finding 7.
- Move of the previous server under `unlocked` fails, so stop: reachable while a server holds the lock. The refuse step before it runs outside that lock; see finding 1.
- No previous server passes, so fall through to today's logic: reachable.
- No fetch of a refused build, and the stop when the pairing's build is refused: reachable.

Card 7 (repin):
- Tent refusal and unlinked refusal in `runFarmStart`: reachable.
- `AskRepin` failure: reachable, including from a pre-change listener, which closes unknown kinds per the `AnUnknownKindIsClosed` row.
- Tented peer refused on the repin kind: reachable; an unreadable peer counts as tented.
- `hub.repin` with no farm held sends nothing: reachable. Its linked check is reachable if the machine unlinks after the mark is written.

**Findings**

1. **BLOCKING** · class: design · location: `_lym/plan/06-start-script-keeps-release.md` (startScriptRun branch, "On any other failure")
   - Summary: a healthy installed release whose probe prints another handshake version reaches the refuse branch. It is recorded refused and dropped, and the script falls through to fetching the pairing's build (a dev hub's build included). That swaps the farm off a working release.
   - The refuse step also runs outside the server's lock (`unlocked`). So it rewrites the update record and the stored release under a live server, while only the later move is guarded.
   - Evidence: `internal/gatecli/pair.go:679-686` (`probe` returns 1 when the printed version ≠ `$version`), `:720-731` (`unlocked`). The existing subtest `AnInstalledServerWhoseProbePrintsAnotherHandshakeVersionIsFetchedAgain` (`pair_integration_linux_test.go:270`) shows a version mismatch is a designed fetch path.

2. **MEDIUM** · class: consistency · location: `_lym/plan/02-listener-reports-and-pushes.md` (`heldRelease`, `hub.report` step 3, old-farm path using `Options.Release.Lym`)
   - Summary: the existing listener guards every use of `Options.Release` with a nil check. The card's new uses (`heldRelease(*Release)`, `Options.Release.Production`, `Options.Release.Lym`) state no nil branch.
   - Production reaches nil when `farmReleaseMachine` fails. `runFarmListen` then passes `Release: nil` with `FarmBinary` set.
   - Evidence: `internal/farmlisten/accept.go:199,232` (`if h.opts.Release != nil`); `internal/gatecli/farm.go:400-403,432,443`.

3. **MEDIUM** · class: design · location: `_lym/plan/02-listener-reports-and-pushes.md` (step 6 exemption)
   - Summary: the exemption that leaves `BuildDown` empty "when the farm runs a release this machine trusts and may install" cannot be decided at report time. The Hello carries only serials, and the offer's manifest arrives later.
   - So the branch either never fires or fires unverified. If it fires, a hub of another build is up on the farm until an install that may never come; an install failing on a non-probe error sets no down reason.
   - Evidence: `internal/farmwire/messages.go:88-93` (Hello holds only serials); `internal/farmlisten/release.go:192-205` (a non-probe install error only logs).

4. **MEDIUM** · class: design · location: `_lym/plan/04-farm-takes-pushed-release.md` (`updater.swap` "Otherwise it removes lymfarm.previous")
   - Summary: today's swap guards renaming its own binary with `keepsOwn := own != previous`. The new removal branch does not carry that guard.
   - On a farm running no release whose start script fell back to `lymfarm.previous`, `own == previous`. The swap would then delete the running server's own binary, which every runner launch uses (`RunnerBinary`). If the following rename into the installed path fails, the farm keeps serving with no binary.
   - Evidence: `internal/farmserve/update.go:398-419`; `internal/gatecli/pair.go:773-777` (the script runs `$previous`); `internal/farmserve/connection.go:410` (runners launch `RunnerBinary`).

5. **LOW** · class: consistency · location: `_lym/plan/04-farm-takes-pushed-release.md` ("A farm with no pin at a push has failed to write the pin…")
   - Summary: the guard's state is also reached when card 3 drops a `ReleaseHeld` that does not decode or whose key does not parse.
   - Card 3's `take` returns only a refusal string and carries no pin-write error. The "write's cause" this refusal names has no source, so it is undefined on every path.
   - Evidence: card 3, the `take` bullet and the "logged and dropped" sentence (`_lym/plan/03-farm-pin-and-records.md`); card 3's `take` signature `func (s *releaseStore) take(held farmwire.ReleaseHeld) string`.

6. **LOW** · class: design · location: `_lym/plan/03-farm-pin-and-records.md` (`RefuseStoredRelease` cut-short promotion) with card 6's branch
   - Summary: a cut-short promotion is finished only when the start script's installed probe fails. When the installed lym passes, the script runs it, and nothing ever finishes the promotion.
   - The farm then runs a lym already recorded refused, with no stored release, and offers nothing. Its holders' pushes are refused as refused builds. `restorePrevious` cannot reach this branch, since it requires `running`, and that requires a stored release.
   - Evidence: card 6's first branch bullet ("A pass runs it"); card 3's `restorePrevious` condition.

7. **MEDIUM** · class: decision · location: `_lym/plan/06-start-script-keeps-release.md` ("When neither succeeds… free the install directory of whatever blocks the write")
   - Summary: the stop is reached mostly when neither binary can execute the mode, such as a corrupt installed release with no previous server. Its way forward names a blocked write that does not exist.
   - Starting again hits the same stop forever. D4 words the way forward only for "cannot write that record", so the parent should rule on the case where no binary can run the refuse mode.
   - Evidence: `internal/gatecli/pair.go:679-686`, where any non-machine exit returns 1, crashes and unexecutable binaries included; decision record D4, "when it cannot write that record, it runs nothing and stops…".

Tool calls: none; everything came from the inherited reading. I created no throwaway repositories.
