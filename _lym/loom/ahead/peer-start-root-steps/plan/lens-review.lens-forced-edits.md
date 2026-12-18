```yaml
lens: forced-edits
outcome: reported
```

Forced-edits lens: I checked what each card's changes force outside the members it names. I found 2 defects.

- **MEDIUM — Card 4 (root-step-scripts), Windows script's `lymfarm watch` step and PATTERN-network-module.** Card 4 moves the Windows script into `lymnet/peerengine` and "keeps the `lymfarm watch` window as today". That step decides whether a hub lives in the distribution by grepping `{hubkey}` in `{hubs}` (`internal/gatecli/farmssh.go:311`; placeholders described at `:232`). `{hubs}` is `farmHubRecords`, built from `standalonestate.HomeStateSubdir`, `standalonestate.LymDirName`, `lymdirs.HubsDirName` and `hubregistry.RecordFileName`. `{hubkey}` is `hubregistry.HubPathKey`.
  - These are lym packages, and `peerengine` may import none of them (PATTERN-network-module: "importing no lym package").
  - No card creates `lymnet/netdirs` counterparts for these names, and none states how the moved script spells them. As planned, the card either fails to build or hard-codes copies of lym's names, which breaks PATTERN-code-conventions.
  - Fix: add `netdirs` `Create` handles for the hub-record path parts and the hub-path key. Then either alias them from `lymdirs`/`hubregistry`, or have `lymdirs` take them from `netdirs`, as PATTERN-lym-files' "`lymdirs` takes the names both modules use from `netdirs`" prescribes.
- **LOW — Cards 4 and 13, `pattern/PATTERN-daemon-wakeups.md`.** Lines 188–190 list "the `lymfarm watch` window's retry in the farm setup script of `internal/gatecli/farmssh.go`".
  - Card 13 deletes that script from gatecli, and card 4 moves the window's retry into `peerengine`'s Windows script.
  - Card 4 also adds a new script loop of the same kind: the logon task retries the `tailscale ip -4` read for up to ten minutes.
  - Cards 6 and 7 edit this background only to add their own Go loops. No card rewrites the stale entry's location or lists the logon task's retry.
  - Fix: put the background under `**Edit:**` on card 4 (or card 13), moving the window entry to the peerengine Windows script and adding the logon task's ten-minute tailnet retry.

Tool calls beyond my context:
1. `lym quarry resolve` over about 30 card glyphs: whether test members sit in the internal or the `_test` package, and whether the method glyphs exist. My context had file names, not package clauses.
2. A repo grep for `SetupSSHD`, `Revoked` readers, `PolicyPeer{` in tests, "setup script" in tests, `refuseUnknownMode` in tests, `farmkit`'s files and `SetupScript` users. These were the callers and assertions the pre-read had not listed.
3. A grep of `cmd/lym/daemonwakeups_test.go` and `PATTERN-daemon-wakeups.md:185-190`, the policy-literal uses, doc mentions of the peer verbs, the mode words in `farmwire/doc.go`, and the functions enclosing `farmpeerlink…:498` and `pair.go:453`. I needed these to confirm the wake-guard list and stale prose.
4. The function enclosing `farmpeerlink_integration_linux_test.go:174`, `serve_test.go:210-230`, and the `{hubkey}` lines in `farmssh.go`. Line 174 turned out to sit in `stayWithNoFarm`, which card 14 already covers; the other two checked the policy literals and the watch window's dependencies.
