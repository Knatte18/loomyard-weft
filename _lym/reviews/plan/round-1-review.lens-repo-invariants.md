```yaml
lens: repo-invariants
outcome: reported
```

Task: the repo-invariants lens over cards 1–12.

## Per-card list

| Card | Seams and tier tags | Doc text and PATTERN | Card order |
|---|---|---|---|
| 1 farm-entry | Held: no seam struct changes; entry test states tier1 | Held: `farmlisten/doc.go` names the moved `ForwardReadyLine`, and later cards edit that file | Held |
| 2 peer-setup-script | Held: `Record`, `Dirs` and `RevokedPeer` have no seam marker; setup test states tier1 | **Broken** with card 4 (F3); **broken** for `PATTERN-cli-cobra.md` (F2) | Held: a missing applied file frees nothing, so the existing policy rows stand |
| 3 package-probe-word | Held | Held | Held: the start still sends bash until card 4, and the stand-in refuses it |
| 4 start-word | Held: no new test file | **Broken**: `PATTERN.md` test-isolation entry (F1), `PATTERN-lym-release.md` (F3) | Held |
| 5 farm-setup-without-sshd | Held | Held | Held |
| 6 listener-link-per-peer | Held: `LeaseRequest` has a seam marker, and the card edits its test `TestDecodePairing` | Held | Held: `State.Peer` still names the first peer, so the start and replace comparisons hold until card 8 |
| 7 pinned-forward | Held: claim test states tier0 | **Broken**: `PATTERN-daemon-wakeups.md` not listed (F4) | Held: `ForwardDestination` keeps its callers until card 8 |
| 8 live-peers | Held: `farmcore` structs have no seam marker | **Broken**: `gatecli/doc.go`, `JoinFacts`/`JoinDue` comments, `docs/overview.md` (F5) | Held: `TestPeerLinkDecidesWhichRunsReachAFarm` sets no second live peer, so its turned-away step stands |
| 9 pinned-loopback-dial | Held | Held: card 12 edits `farmserve/doc.go` later | Held: built test servers carry `-test-root` |
| 10 peer-link-relay | Held: no new test file | **Broken**: `PATTERN-cli-cobra.md` (F2) | Held: `gatecli`'s dependency list lacks `peercli`, so no import cycle |
| 11 relay-key-line | Held | **Broken**: new lock in the peers directory (F6) | Held |
| 12 own-user-links | Held: `farmserve` structs have no seam marker; link test states tier1, the other tier0 | **Broken**: `PATTERN-daemon-wakeups.md` (F4) | Held |

## Findings

**F1 — BLOCKING, decision. Card 4 (`04-start-word.md`, Intent on `PATTERN-test-isolation.md` and the `TestFarmPair` step).**
- The card breaks the `PATTERN-test-isolation` entry, which no PATTERN change declares.
- The entry says "a farm server started only through `lymbin`". The background narrows that to `lymbin.StartFarm` or `lymbin.StartUnprivilegedFarm`.
- Card 4's `TestFarmPair` step starts a server through `sshkit.ForcedCommand`, `unshare` and the farm entry.
- The card rewrites only the background to allow this. `PATTERN.md`'s line stays and then contradicts it.
- The decision record and the overview declare only `PATTERN-gate-farm`.
- Fix: have the parent record a `changes` entry for `PATTERN-test-isolation` and fence its new line on a card that edits `PATTERN.md`. Otherwise, start the server in that step through `lymbin`'s helpers.
- Evidence: `PATTERN.md:77`; `pattern/PATTERN-test-isolation.md:193-197`; decision record `## PATTERN changes`.

**F2 — MEDIUM, consistency. Card 10 (`10-peer-link-relay.md`), also card 2.**
- `pattern/PATTERN-cli-cobra.md` names the packages `peercli` uses: `peerengine`, `farmcore`, `gateslot`, `fabricengine`, `machinename`, `tenting`, `agentname`, `lymcwd` and `lymdirs`.
- Card 2 adds `selfexec`. Card 10 adds `gatecli`, `hubregistry` and `hubgeom`.
- No card lists that file.
- Fix: add `pattern/PATTERN-cli-cobra.md` under `**Edit:**` on card 10.
- Evidence: `pattern/PATTERN-cli-cobra.md:82`.

**F3 — MEDIUM, consistency. Card 4 against card 2 (`pattern/PATTERN-lym-release.md`).**
- Card 4's replacement text says a farm's *first* `lym` is the operator's own.
- Card 2's script installs the operator's `lym` on every run where `cmp` finds a difference, including over an installed signed release that is newer. The background would then deny an exception the plan creates.
- Card 4 drops only the two exceptions that rest on the script and its fetch. The bullet "A hub on a build from before this rule keeps its own start script" appears to stay. It is false for a farm whose setup script ran, since the forced command refuses a bash program.
- Fix: state that each run of the peer setup script installs the operator's `lym`, and limit or drop the earlier-build bullet.
- Evidence: `pattern/PATTERN-lym-release.md:27-30`; card 2 script step 3.

**F4 — MEDIUM, consistency. Card 12 (`12-own-user-links.md`), also card 7.**
- `pattern/PATTERN-daemon-wakeups.md` describes each unbounded wait by file, the farm's dial loop and the listener's SSH forward among them.
- Card 12 adds `internal/farmserve/link.go` to `unboundedWaitFiles` but adds no bullet for its `hubs` loop.
- Card 7 makes the forward go on at the ceiling wait after its capped count. The forward's bullet needs a check against that; I did not see its last lines.
- No card lists the file.
- Fix: list it under `**Extends:**` on card 12, and under `**Edit:**` on card 7 if the bullet names the cap.
- Evidence: `pattern/PATTERN-daemon-wakeups.md:151-172`; `cmd/lym/daemonwakeups_test.go:75-82`.

**F5 — MEDIUM, consistency. Card 8 (`08-live-peers.md`).**
- Card 8 lists `internal/gatecli/doc.go` under `Uses`, as unchanged. That doc says every farm path of a call starts and forwards to the chosen peer's destination in place of `gate.farm.ssh`.
- For an own-user chosen peer, card 8 gives no destination, start or forward.
- The comments of `farmcore.JoinFacts` and `JoinDue` say the hub must have a destination to pair with. Card 8 makes a pairing due for a peer with none, and targets neither.
- `docs/overview.md` says `pair` writes the setup script and starts the farm over SSH. Card 8 changes that and does not list the file.
- Fix: move `internal/gatecli/doc.go` to `**Edit:**`, and add `internal/farmcore#JoinFacts`, `internal/farmcore#JoinDue` and `docs/overview.md`.
- Evidence: `internal/gatecli/doc.go:404`; `JoinFacts` and `JoinDue` in `internal/farmcore/listener.go`; `docs/overview.md:1321`.

**F6 — LOW, consistency. Card 11 (`11-relay-key-line.md`).**
- `SyncLinkLine` takes "a lock of its own beside the record", a new file in the peers directory.
- `pattern/PATTERN-lym-files.md` says what that directory holds. Cards 2 and 7 extend it for their files; card 11 does not.
- Card 11 also targets no `lymdirs` name and does not say how the lock is named.
- Fix: name the lock in `lymdirs`, or derive it from the record's path and say so, and add the pattern file under `**Extends:**`.
- Evidence: `pattern/PATTERN-lym-files.md:128`.

## Tool calls (6)

1. `farmpeerlink_integration_linux_test.go` 130–506: only its opening was in context, and I needed it to judge cards 6 and 8 against its steps.
2. Grep of seam markers, guard lists and `Options.Peer`/`Forward` users: the manifest lacked them.
3. `farmlisten/doc.go` and the `gateslot` farm text: not read before. Only the opening of the output was shown.
4. Grep of `pattern/`, `PATTERN.md` and `docs/` for farm and peer text: the background files had come back truncated.
5. `farmserve/doc.go`: not read before.
6. Sections of `PATTERN-daemon-wakeups.md`, `PATTERN-cli-cobra.md`, `PATTERN-lym-files.md`, `gatecli/doc.go` and the overview: earlier greps gave single lines. The output was cut after its opening, so F2, F4, F5 and F6 rest on the lines call 4 printed.

I created no throwaway repository.
