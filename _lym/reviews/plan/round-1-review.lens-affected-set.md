```yaml
lens: affected-set
outcome: reported
```

Task: affected-set lens. For each change a card makes, the set of readers and asserters, and which cards cover it.

**Per change: the set found, and the cards that cover it**
- **`Record.Setup` / `RevokedPeer.Setup` removed, freeing by boot (card 1).** Readers are `record.go`, `setup.go` and `peerengine_test.go:255`. Covered by card 1.
- **`netdirs.PeerSetupAppliedName` and `Dirs.appliedPath` deleted (card 1).** The set is:
  - `setup.go:85` and `:331`
  - `dirs.go:70`
  - `peerengine_test.go:259`
  - `pattern/PATTERN-lym-files.md:137`
  - `lymnet/peerengine/doc.go:23`

  No reader outside lymnet. Covered by card 1.
- **`PolicyPeer.PublicKey` added (card 2).** Hand-built `PolicyPeer` literals sit in:
  - `connection_test.go:130`, `serve_test.go:216`
  - `farmkit/probes.go:96`
  - `farmlive/ownuser_integration_linux_test.go:34`
  - `gatecli/pair_integration_linux_test.go:382`, `farmpeerlink_integration_linux_test.go:240`

  No reader other than the new keys mode decodes the key, so they need no change. Covered.
- **Peer setup script rewritten, `SetupScriptPath` readers (card 4).** The set is:
  - `farmkit/peers.go:45` (`SetupSSHD`): card 4
  - `setup_integration_test.go`: cards 1 and 4
  - `peercli/cli_test.go:183` (in `TestPeerVerbs`): card 10
  - `peercli/verbs.go` `setupNote`: card 10

  Covered.
- **The hub stops writing `lymfarm-setup.cmd` and `lymdirs.FarmSetupScriptName` is deleted (card 13).** Code and tests are covered by card 13:
  - `gatecli/pair.go` (`runFarmPair`, `farmPairCmd`)
  - `farmmachine.go`, `farmssh.go`
  - `farm_test.go` (`TestRenderFarmSetupScript`, `TestWriteFarmMachineSetup` at :922/:1041, `TestFarmLackingWarning` at :1051)
  - `pair_integration_linux_test.go:238` (`TestFarmPair`)
  - `gatecli/doc.go`, `farmdoc.go`, `gateslot/template.yaml`

  Docs are covered by card 15: `docs/gate-farm.md`, `overview.md`, `languages.md`, `rust-hub.md` and `pattern/PATTERN-gate-farm.md`.

  **Missed:** `internal/gateslot/doc.go:153` and `internal/lymdirs/doc.go:29` (finding 1).
- **`SetupPort` meaning moves to `SSHPort` (card 9).** Readers are `peercli/verbs.go:64` (`setupNote`, card 10) and `:153-154` (`runOffer`, card 11). Covered.
- **`farmserve.MissingPackages` moves to peerengine (card 9).** Readers are `entry.go:63`, `export_test.go:12` and `provision_test.go:149` (`TestMissingPackages`). Covered by card 9.
- **`spawnOwnUserServer` moves, `lymdirs.OwnFarmStartLogName` becomes an alias (cards 8, 12).** Readers are `machinecli/farmserver.go:83` and `cli.go:156`. Covered by card 12.
- **"Peer setup script" wording in messages and tests (card 14).** `peercli/cli_test.go:333` (the list row) is in card 14's list. Covered.
- **New files in the peers directory and new unit files (cards 4, 7, 8).** These are `lym-farm-setup.cmd`, `peer-service.lock`, `peer-service.log` and the user units under `~/.config/systemd/user`. The passage that lists the peers directory's files, `pattern/PATTERN-lym-files.md:133-141`, is edited only by card 1, and only for the setup record directory. **Missed** (finding 2).
- **`PATTERN-lym-release.md:44-46`** names the peer setup script installing lym. That still holds after the change, so nothing is needed.

**Findings**

1. MEDIUM, consistency, card 13 (`13-hub-drops-windows-script`).
   - **Summary:** two package docs still say that `lym gate farm pair` writes the farm machine's setup script, and card 13 lists neither as an Edit target.
     - `internal/gateslot/doc.go:153` reads "The farm machine's setup script, which `lym gate farm pair` writes, installs them".
     - `internal/lymdirs/doc.go:29` says `FarmMachinesDirName` "holds each farm machine's setup script and record". Card 13 deletes `FarmSetupScriptName`, yet lists `lymdirs/doc.go` under Uses only.
   - **Fix:** add `internal/gateslot/doc.go` and `internal/lymdirs/doc.go` to card 13's Edit list. Each should say the hub keeps the farm machine record alone, and that the packages line names the farm machine's root step.
   - **Evidence:** the grep hits at `internal/gateslot/doc.go:153` and `internal/lymdirs/doc.go:29`.

2. LOW, consistency, cards 4, 7 and 8 (method).
   - **Summary:** `pattern/PATTERN-lym-files.md`'s list of the peers directory names each file the directory holds. Cards 4, 7 and 8 each add a file there or a new machine-wide placement, and none of them lists that background:
     - card 4: `netdirs.WindowsSetupScriptName`
     - card 7: `netdirs.PeerServiceLockName`
     - card 8: `netdirs.PeerServiceLogName`, plus the user unit files in `&lt;configHome&gt;/systemd/user`

     Card 1 edits that passage for the setup record directory only.
   - **Fix:** add `pattern/PATTERN-lym-files.md` to cards 4, 7 and 8 (or move all the edits to one card that runs after them). The passage should name the Windows script, the peer service's lock and log, and the unit directory.
   - **Evidence:** `pattern/PATTERN-lym-files.md:133-141`.

Tool calls:
1. Grep across the repository for code readers of the changed symbols, and docs naming the scripts. The manifest held only the files the cards name, not the full set of readers.
2. Grep of the uncovered hits in context, to see whether each is stale and which card lists it.
3. awk for the tests enclosing the old-script reads, plus the `PATTERN-lym-files` passage, to match hits to the cards' test lists. The manifest lacked both.
4. Grep for `PolicyPeer` literals, to find decoders and builders affected by the new `PublicKey` field outside peerengine.

No throwaway repository was created.
