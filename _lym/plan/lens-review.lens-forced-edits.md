```yaml
lens: forced-edits
outcome: reported
```

Task: forced-edits lens review of the 12-card plan. Findings only.

**MEDIUM: card 4 falsifies `PATTERN-lym-release` and lists nothing there.** The card deletes `TestStartScript` and the start script.
- `pattern/PATTERN-lym-release.md:18` names `TestStartScript` in `internal/gatecli` as what holds a clause.
- Its lines 27–30 describe a hostile machine "through the start script" and "A farm that holds no release takes the starting hub's build". Neither is true after the card.
- Fix: add `pattern/PATTERN-lym-release.md` under `**Edit:**`. It should say that the first `lym` is the operator's own, installed by the peer setup script.

**MEDIUM: cards 4 and 6 leave way-forward messages that can no longer succeed, on the state card 6 makes common.** Card 6 raises `ProtocolVersion` to 16, so every earlier farm meets these messages:
- `internal/farmlisten#hub.newRelay` (`relay.go:136`): "run `lym gate farm pair` … hands the farm a fresh pairing over SSH, so it runs this build's `lym`". After card 4 a pairing fetches no `lym`.
- `internal/farmlisten#State.DownReason` (`state.go:166`) gives the same step. Card 6 lists it only under `Uses`, "without a change".
- Card 6 lists `hub.newRelay` and `TestLeaseOfAFarmOfAnotherProtocolIsRefused`, but for other reasons. That test asserts `` `lym gate farm pair` `` at `relay_test.go:111`, so rewording the message forces that assertion too.
- Fix: the step becomes a signed release, or the peer setup script on the farm machine. `DownReason` moves to `**Edit:**`.

**MEDIUM: card 4 misses many of the texts that describe the deleted start script.** It lists three `lymdirs` names, `farmdoc.go` and two docs. A search for `start script` also finds these:
- `internal/lymdirs/dirs.go:533` (`FarmInstallDir`), `:601` (`FarmServerLockName`) and `:617` (`FarmPreviousServerName`)
- `internal/farmserve/doc.go:65` and `internal/farmserve/update.go:514`
- `internal/farmlisten/doc.go:123-131` and `internal/farmlisten/bootstrap.go:56`
- `cmd/lym/farm.go:141` and `:269`
- `internal/farmwire/doc.go:168-173`, and `pairing.go:2`, `:16-17`, `:41`, `:57`. These can stay frozen, but they should say that only earlier builds' scripts rely on them.
- `internal/testkit/lymbin/farm_linux.go:1`, `:23`, `:43` and `lymbin.go:8`
- `pattern/PATTERN-test-isolation.md:193`, `:197`

**MEDIUM: card 8 can leave `internal/farmlisten#State.ForwardDestination` with no production caller, and no card deletes it.**
- Its callers are `farm.go:189`, `pair.go:596` and `farmssh.go:378`.
- Card 8 replaces the first two with `servesLinks`. Card 7 rewrites the third, `awaitFarmForward`, to read the peer's link.
- `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (`cmd/lym/testonlycode_linux_test.go`) fails on an unreached production function. It runs under the `upkeep` key alone, so no run gate shows it.
- Fix: delete the method on card 8, or say that `recordedLinks` uses it.

**LOW: card 1 lists `internal/farmserve/doc.go` under `Extends`, but the card makes an existing line false.**
- The Policy section says "The pairing's peer is the sender's own claim until the forced command of its login names the peer". Card 1 adds that forced command and check, so the line must be rewritten.
- Fix: move the file to `**Edit:**`.

**LOW: command help texts go stale on cards that do not list their builders.**
- `internal/gatecli#statusCmd`: its `Long` enumerates the farm object (`status.go`), and card 6 adds `others` to it. No card lists it.
- `internal/gatecli#farmListenCmd`: its `Long` says "It holds only the chosen peer's farm, and drains once another peer is chosen" (`farm.go:277`). Card 8 falsifies that, and only card 7 lists the glyph.
- `internal/gatecli#farmStartCmd`: card 8 adds a refusal for an own-user peer.
- `internal/gatecli#farmPairCmd`: card 8 adds the own-user path, which writes no setup script and logs in nowhere.

**LOW: card 8 leaves comments outside its targets false.**
- `internal/farmcore#ListenFacts` (`ForwardUnset`) and `internal/farmcore#ListenRefusal` say that an SSH transport needs this machine's SSH destination. The card changes that to "and no peer is live".
- `internal/hubview/gateruns.go:200`, in `readFarmQueue`, says "A listener connects to one farm machine at a time".

**LOW: card 5 leaves a dead fixture in `internal/viewcli#pairFarmMachine`.**
- `farm_linux_integration_test.go:60-67` writes `~/.ssh/id_ed25519.pub` only because `pair` demanded a public key file. Card 5 removes that demand, so the key and its directory serve nothing.

**LOW: card 5 lists `internal/gatecli#writeFarmMachineRecord` with no word on the change.**
- The helper is in `farmthrottle_test.go:22` and fills `farmMachine.Keys`, which the card drops, so the edit is forced. The card's Tests list omits it.

**LOW: a root-run farm's way forward is incomplete after card 5.**
- `internal/farmserve/probe.go:128` tells the operator to run the `pair` setup script and then pair again. That script no longer opens the login, so the pairing fails until the peer setup script has run too. No card lists this refusal.

Tool calls:
1. Searched for `start script`, users of the deleted helpers, and `pair`/`start` callers; my context lacked a repository-wide search.
2. Resolved the listed glyphs and searched guard lists and `template.yaml`; most of these glyphs had not been resolved.
3. Read the `internal/viewcli` farm test and searched for `LeaseRequest` literals; that test had not been read.
4. Read `PATTERN-lym-release.md`, `writeFarmMachineRecord` and the pairing messages; none was in context.
5. Read the hub view's farm state, `farmPairCmd`'s help and the peer field readers; these were only partly in context.
6. Searched for readers of `Farm.SSH` and `ForwardDestination`, and read the throttle code; the full caller set was missing.
