```yaml
lens: code-scope
outcome: reported
```

**Lens code-scope:** trace each change in the diff to a decision, and each decision to its changes.

**No findings.** Every change traces to a decision or is forced by a traced change, and every decision is built.

**Per change (plan card → decision)**

| Change | Traces to |
|---|---|
| `sshdest` leaves `farmcore`; `peercli`, `farmcore/peers.go`, the leaf-package and cli-cobra docs (card 1) | D2 |
| `spawn` start, wait, detach and adopt; `filelock`; `gitstore` farm acts; `netlog` and its wiring in `main.go` (cards 2–5) | D2 (module counterparts the moved farm code needs) |
| `netdirs` farm names with `lymdirs` aliases (card 6) | D2, D3 |
| `farmlang`, `gateslot.FarmFacts`, the `netkit` fact sets, the contract test in `cmd/lym`, the kind-list tests (card 7) | D3 |
| `farmwire` moves and its layouts go to `farmlang`; listener channels by name (cards 8, 9) | D2 |
| `farmjob`, `gateJobs`, the job stand-in and starter, the server seams, `toolfloors.go`, the modes entry point (cards 10–13) | D3; D2 for the thin `cmd/lym` wiring |
| `runslot.go` (card 12) | D2, and the Goal's slot-pool counterpart |
| `internal/farmlive` and the tests moved onto the starter (cards 14, 15) | D3 (release tests stay on `lymbin`; module tests use stand-ins) |
| Listener, `farmcaller`, server and kit move; rewiring of `gatecli`, `gateslot`, `hubview`, `viewcli`, `machinecli`, `tools/deploy` and docs; `go.mod`/`go.sum` (card 16) | D2 |
| `lease.go` moves beside the listener, with the gate-farm background update | Added: farm lease client |
| `gocmdenv.Local` removed (card 16 lists it) | Forced by the move |
| `InitEmpty`, `TakePack`, `CheckOutTree`, `Farm.Settings`, `FarmToolchainDirName` removed, and their tests (card 17) | Forced by the move |
| sshd container and its tests (card 18) | D6 |
| Layer and import guard, `PATTERN-network-module`, the stand-ins and isolation entries (card 19) | D2, D3 and the declared PATTERN changes |
| Eight shortened `PATTERN.md` lines (card 19) | The eight added "Shorten" entries |
| Guard path lists, tier-purity bans, testkit scan, literal-scan exemptions, `lymbin` comment, pattern backgrounds | Forced by the moves and the starter |

**Per decision**

| Decision | Built by |
|---|---|
| D2 | cards 1–6, 8, 9, 12, 13, 16, 19 |
| D3 (job interface and language facts; the hub facts reader is out of this part) | cards 7, 10–15 |
| D6 | card 18 |
| Added F14 (creel mail stays on Slack) | No creel change, as asked; channels by name from card 9 |
| Added F15 (later root steps) | Record edit only; no change asked of this diff |
| Added: eight PATTERN shortenings | card 19. I spot-checked the backgrounds, and each still carries the cut detail, mostly in its unchanged opening or `Rule:` line. |
| Added: no boot id file path | `Host` has no such field |
| Added: farm lease client | card 16 |

One note outside this lens: the shortened entries' background files keep the old, longer text in their opening and `Rule:` lines. Card 19 asks for exactly that, so I did not file it.

**Tool calls**
1. Diffs of `PATTERN.md`, `gocmdenv`, `langtable`, `lymdirs`, `lymbin` and `tools/deploy`: the manifest had only the `pattern/` diff.
2. Plan cards 17 and 19: the manifest had the plan overview, not the cards.
3. History and card references for `gocmdenv`: to trace a removal that card 17 does not list.
4. Grep of the backgrounds for the cut wording: the manifest had only the changed hunks.
5. Head of `PATTERN-pair-remote.md` and a `Rule:` grep: to settle the one entry call 4 left open.
