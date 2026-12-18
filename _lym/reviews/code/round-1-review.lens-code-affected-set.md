```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. I looked for callers, docs and rule files that the diff's changed behaviour leaves wrong.

**Per change, the set found**

| Change | Set and coverage |
|---|---|
| Offer may carry no release key or host, and carries hubs and packages | `peerengine/doc`, `peercli/doc`, `offer` Long, `unlinkedWayForward`, `peerCause` and the tests are covered. `gate-farm.md` token description is not (F6). |
| `approve` takes a pending offer, default hubs, pin on yes | approve Long and `peercli/doc` are covered. The `--hubs` flag help is wrong (F1). `gate-farm.md` hub defaults are stale (F2). |
| New verb `peer join` | Long and `peercli/doc` are covered, and so is `gate-farm.md`. The `overview.md` peercli line is not (F4). |
| Packages travel to the setup script, lacking lines reworded | gatecli, gateslot, template, langtable, farmserve, `rust-hub.md`, `languages.md` and `gate-farm.md` are covered. `overview.md` is not (F3). |
| New unbounded waits (discovery, link) | `unboundedWaitFiles` covers both. The daemon-wakeups background covers discovery only (F5). |
| New frames 25–27 and farmwire speaker | `farmwire/doc`, `TestDecodePairing` and `TestFarmRunRoute` are covered. |
| New packages, files and interface | The layer list, network-module, lym-files, stand-ins, lym-release and `overview.md` tree are covered. |
| Declared PATTERN changes | All five `PATTERN.md` lines match the declared text, and the dropped clauses are present in the backgrounds. The new peer-join background has a false statement (F7). |
| Commit trailers | The three `Loosened-Check` trailers are present. No `Pattern-Departure`. No stencil changes. |

**Findings**

- **F1. MEDIUM, design.** `internal/peercli/cli.go`, `approve --hubs` flag help.
  - The help says "default: the offer's hubs the peer's record does not list as declined".
  - That default exists only on the pending path (`approvePending`, which calls `undeclinedHubs`).
  - With `--offer` and no `--hubs`, `runApprove` passes nil hubs. `Approve` then accepts no hub and records every offered hub as `Declined` (`lymnet/peerengine/record.go:218-223`, `:241`).
  - An operator who trusts the help gets no grant, and `needsApproval` then treats those hubs as answered.

- **F2. MEDIUM, consistency.** `docs/gate-farm.md:210` and `:436`.
  - Line 210 says "`--hubs` lists the origin repositories of the hubs whose runs this machine takes, none without it".
  - Line 436 says "since an approval takes no hub without it".
  - Both are false for `lym peer approve <machine>` with no `--offer`, which accepts all the offer's undeclined hubs.
  - Line 436 sits in steps that say "`lym peer offer` and `lym peer approve`".

- **F3. MEDIUM, consistency.** `docs/overview.md:1403`.
  - It still says of the `gate.farm.packages` names "which the farm machine's operator installs in its distribution".
  - The diff moves installation into the peer setup script and fixes the same sentence in `gate-farm.md`, `rust-hub.md` and `languages.md`, but not here.

- **F4. LOW, consistency.** `docs/overview.md:419`.
  - The `internal/peercli/` line lists the `lym peer` verbs (`start`, `offer`, `approve`, …, `link`) and omits the new `join`.

- **F5. MEDIUM, consistency.** `pattern/PATTERN-daemon-wakeups.md:169-171`.
  - The diff adds `lymnet/peerservice/link.go` to `unboundedWaitFiles` in `cmd/lym/daemonwakeups_test.go`.
  - The background's list of unbounded waits gets no entry for it. It has a link's `Receive` loop, a `writeLink` loop woken by rechecks and kicks, and the one-second `sendFloor`.
  - The discovery entry also omits `Kick` wakes and the accept loop.

- **F6. LOW, consistency.** `docs/gate-farm.md:181-182` and `:196`.
  - "The token names …" omits the hubs and their OS packages, and the login user and port a WSL token carries in place of a destination.
  - "the release key it trusts" does not say a token may carry none.

- **F7. MEDIUM, consistency.** `pattern/PATTERN-peer-join.md:22-23`.
  - It says "a pairing with such a machine, or between two distributions, takes the token flow", where "such a machine" is a WSL distribution.
  - A single WSL machine does pair through discovery, because the other side dials it (D12).
  - `TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending` pairs a WSL "beta", and `gate-farm.md` says "the other machine dials it". Only two distributions need the token flow.
  - Line 11 of the same file also says a "machine of another user … run[s] no discovery". Such a machine runs discovery; it is just neither dialled nor answered.

**Tool calls**
1. grep for offer, approve, trust and start wording across `docs`, `pattern`, `internal` and `lymnet`: the manifest had only narrower word searches.
2. grep for "peer service", plus spans of `overview.md` and `gate-farm.md`: those unchanged passages were not in my context.
3. `overview.md` peercli lines, `cli.go` start Long, the daemon-wakeups list and `gate-farm.md` approval spans: not in my context.
