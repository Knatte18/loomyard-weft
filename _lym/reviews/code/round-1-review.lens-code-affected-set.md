```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, finding what the diff's changes leave wrong outside the lines it touches.

**Affected set, per change**

| Change | Set checked | Covered? |
|---|---|---|
| Verbs write no script; root step is `lym peer start` | production messages, `docs/`, `pattern/`, tests | Messages reworded. Their ordering is wrong (F2). |
| `offer` without `--ssh` needs a recorded port | gate-farm doc walkthroughs, `serve` offer note, refusals naming `offer` | Not covered (F1, F2) |
| `Record.SetupPort` now reads `SSHPort` | callers in `peercli/verbs.go` | Covered |
| `PolicyPeer.PublicKey`, `RevokedPeer.Boot`, removed `setup` keys, `setup-applied` | readers, docs, lym-files | Covered |
| `lymfarm-setup.cmd` and `setup_script` removed | readers of the field, constants, docs | Readers covered; dead aliases left (F4) |
| New `lym farm keys` and `peer-service` modes, `lym peer start` | usage line, farm docs, daemon-wakeups, lym-files | Covered |
| `lym machine start` starts units and the peer service | cli help, `doc.go`, `docs/overview.md`, README | `overview.md` stale (F5) |
| `missingPackages` moved, spawn code moved to `farmserve` | callers, tests | Covered |
| New constants (watch mode, log path) | existing named constants | Repeated literals (F3) |
| systemd stand-in, daemon waits | stand-ins and daemon-wakeups backgrounds, `unboundedWaitFiles` | Covered |
| Declared PATTERN changes; departure trailers | no commit in the range carries a trailer | None to check |

**Findings**

**F1. MEDIUM, design: `docs/gate-farm.md:340-349`, the own-user linking walkthrough now fails at step 3.**
- Step 1 runs only `lym peer serve on --own-user`, and step 3 runs `lym peer offer <sender>` on the runner.
- `runOffer` in `internal/peercli/verbs.go:140-161` reads own-user mode with no `--ssh` and calls `offerDestination`. That refuses with "records no SSH port yet" until `lym peer start` has run.
- No step runs `lym peer start`.
- The same applies to the note after `serve on --own-user` (`docs/gate-farm.md:329-330`), which names `lym peer offer` alone.

**F2. MEDIUM, design: the printed order "offer, approve, then `lym peer start`" does not work on a farm machine.**
- The order appears in `docs/gate-farm.md:153`, `lymnet/farmserve/entry.go` (RunEntry's unapproved-peer refusal), `lymnet/farmserve/peers.go` (`admit`), `internal/peercli/list.go` (`unlinkedWayForward`) and `internal/gatecli/farmpeer.go` (`peerCause`).
- With a farm user and no earlier `start`, `lym peer offer` without `--ssh` is refused (`verbs.go:140-161`).
- With no farm user yet, the mode is none, so the offer names no destination and the sender cannot reach the farm.
- `lym peer start` and its root steps have to come before the farm machine's offer.

**F3. BLOCKING (a listed constraint, `PATTERN-code-conventions`, named constants), consistency: new literals repeat existing names.**
- `lymnet/peerengine/setup.go:40` declares `farmWatchMode = "watch"`, a copy of `farmwire.WatchMode` (`lymnet/farmwire/pairing.go:27`). No non-test `farmwire` file imports a `lymnet` package, so `peerengine` can use the constant without a cycle.
- `lymnet/peerengine/windowssetup.go:15` spells the farm user's name again in `farmLogonLog = "lymfarm\\logon.log"`. The deleted code built that path from `lymdirs.FarmUserName`, and `netdirs.FarmUserName` exists.

**F4. LOW, consistency: `internal/lymdirs/dirs.go:504,531,630,633` keeps aliases that nothing reads.**
- `FarmToolchainParent`, `OwnFarmStartLogName`, `FarmRAMRootDir` and `FarmRAMRootSize` appear only at their declarations across `internal/` and `cmd/`.
- Their readers were the deleted script renderer and spawn function.

**F5. LOW, consistency: `docs/overview.md:413` and `:1250-1256` describe `lym machine start` without the peer service.**
- Line 413 names only the own-user farm server, and the block at 1250 names neither process.
- The verb now also starts the peer service, through units.

**Outside my lens:** the hold window is titled `lym farm hold`, while card 4 says `lymfarm SSH`, and no commit message records the change.

**Tool calls** (4 of 6):
1. Grep for `watch`/`farm` constants, `lymdirs` alias use and `SetupPort`/`setup_script` readers: these searches were not in context.
2. Grep of `docs/`, `pattern/` and README for peer and machine verbs: only setup-script terms had been searched.
3. Line ranges of `docs/gate-farm.md`: the diff showed only its changed hunks.
4. Alias use with `-w`, `runOffer`'s mode switch, `overview.md` lines and `farmwire` imports: the diff cut these off or did not include them.

I created no throwaway repositories.
