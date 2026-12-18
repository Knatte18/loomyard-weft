```yaml
lens: code-affected-set
outcome: reported
```

**Lens: code-affected-set.** Checked whether each change's callers, tests, docs and PATTERN files were updated with it.

**Per change: the set found, covered or not**
- **Lacking-package way forward** (now `lym peer start` plus the approve command, replacing the apt-get line)
  - Set found: `gatecli` (`farmInstallCommand`, `farmLackingWarning`, `pair.go`, `doc.go`, `farmdoc.go`), `farmserve/provision.go`, the config comments (`gateslot` `config.go`, `doc.go`, `template.yaml`; `langtable`), `farmserve` `language.go` and `doc.go`, and `docs/{gate-farm,languages,rust-hub,overview}.md`.
  - Result: covered. A repo-wide grep finds no `apt-get install --no-install-recommends` left outside `_lym` and `.lym`.
  - Checked but not stale: `gatecli/pair_integration_linux_test.go:245` asserts the pair line `Run \`lym peer start\` in the farm machine's distribution`, which the diff does not touch.
- **MakeOffer and approve no longer refuse a machine that trusts no key**
  - Set found: `peerengine` tests, `peercli` offer help, the list way-forward, `gatecli/farmpeer.go` `peerCause`, `farmroute_test`, and the docs.
  - Result: covered.
  - Checked but not stale: the remaining `trusts no release key` hits in `gatecli/farmssh.go:559` and `gatecli/farmdoc.go:121` belong to a different verb, so they are unaffected.
- **Offer shape** (hubs, `SSHUser`/`SSHPort`, optional release key)
  - Set found: `ReadOffer`, `checkOffer`, and the `peercli` offer and approve paths. `docs/gate-farm.md` and `peerengine/doc.go` describe the token.
  - Result: covered.
- **New files and farmwire frames**
  - Set found: the `pending.json` and `peer-service.json` names, the `farmwire` frame values 25 to 27, and the `farmwire` route test.
  - Result: covered. `pattern/PATTERN-lym-files.md`, `PATTERN-network-module.md`, `PATTERN-test-stand-ins.md`, `PATTERN-daemon-wakeups.md` and `PATTERN-lym-release.md` carry the additions. `TestFarmRunRoute`, `networkLayerPackages` and `daemonwakeups_test` are updated.
- **Declared PATTERN changes**
  - `PATTERN.md` carries `PATTERN-peer-join` verbatim and the four shortened lines verbatim, and `pattern/PATTERN-peer-join.md` exists.
  - Each dropped clause is present in its background file: raw git, the shim and the freeze, and the git-output parse rule in `gitrepo-client-boundary`; the Finalize, registry and pusher clauses in `owner-machine`; the cross-hub, Slack relay and tented-to-untented clauses in `agent-addressing`; the routes and the older lym's write in `tent-exits`.
  - The test names cited in `PATTERN-peer-join` exist: `TestAPeersLoginIsHeldToItsForcedCommandAndPorts` and `TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot`.
  - Result: covered.
- **Glossaries and `docs/overview.md`**
  - Both glossaries carry the three terms, and `peer service` and `pairing code` are in the core glossary.
  - `overview.md` names `lymnet`, `peerservice`, `tailnet` and `join`.
  - Result: covered.
- **Retired `gate.farm.slots` removed from `docs/gate-farm.md`**
  - `gateslot` code and tests still drop the key with a warning.
  - The record's acceptance criterion asks for the docs to drop it, so this is consistent and not a finding.
  - Result: covered.

**Findings:** none. I found no member of the affected set left stale.

**Not verified:** the commit-trailer checks (`Loosened-Check`, `Pattern-Departure`) and the stencil-wording check, which I did not search for.

**Tool calls**
1. A grep for `apt-get install --no-install-recommends`, the two PATTERN-cited test names, and `trusts no release key` (my context lacked the other callers).
2. A grep for `gate.farm.slots`, `.md` files naming `peerengine` or `peercli`, and `machine release trust` (stale references outside the diff).
3. A grep for stale install-wording and a check that `PATTERN.md` carries the `peer-join` line.

No throwaway repositories were created.
