```yaml
lens: guard-reach
outcome: reported
```

Task: guard-reach lens. For each guard, refusal or branch the cards add, I traced whether a real entry point reaches it.

**Per guard, reachable or not**

- **Card 1, peerengine:**
  - `ReadOffer`'s bad prefix or bad decode: reachable through `approve --offer`.
  - `Approve`'s machine mismatch, no trusted key, differing release key, first approval with no token, and the full port range: all reachable.
  - `MakeOffer` with no trusted key: reachable.
  - `PolicyInRecord`: reachable, since the record's `Mode` is `own-user`.
  - `PolicyAwaitsSetup`: reachable. It also fires on a machine that only sends, where it should not (F2).
  - `Revoke`'s farm-user branch, which moves the peer's ports to `Revoked`: **not decidable from its inputs** (F3).
- **Card 3, peercli:**
  - The tent and `LYM_STRAND_NAME` refusals on `approve` and `serve on`: reachable.
  - `--slots` below 1: reachable.
  - `offer --ssh` naming another user on a farm-user machine: reachable.
  - `revoke` of a machine the record lacks: reachable.
- **Card 4, the `peer-grant` shell-guard row:** reachable for the plain forms. A script or a variable gets past it, which the card's stated bound already allows.
- **Card 6, farmcore:** `PeerNoneApproved`, `PeerSSHUnmatched`, `PeerUnlisted`, `PeerUnreachable` and `BarNoPeer` are all reachable. `BarNoPeer` sits right after `BarFarmOff`, and production sets the peer bar on every in-hub call with the farm on.
- **Card 7, farmserve:**
  - `checkServable`'s empty, non-plain or `..` peer and its empty origin: reachable on both the stdin path (`readNewPairing`) and the handoff path (`handoff.go:187`).
  - The drop of an earlier build's pairing: reachable at every start, the `-swapped` start included (`serve.go:278` runs on both paths).
  - `connection.admit`'s three refusals: reachable. The peer they admit is only the name the sender claims (F4).
  - `answerLease`'s second admission: reachable through a revoke or `serve off` that lands between queueing and the grant.
  - The cap skip in `grantHeads`: reachable. A check outside the card's targets keeps it from working (F1).
  - The policy guard as a whole: a server started with `-test-policy` skips it (F5).
- **Card 8, farmlisten:** the refusal case in `DownReason` and setting or keeping `RefusedSince` are reachable.
- **Card 9, gatecli:**
  - `farmBar`'s mapping of `BarNoPeer`: reachable.
  - `startFarmInBackground`'s barred check: reachable when `gate.farm.ssh` is set.
  - `startFarmOverSSH`'s barred refusal: **unreachable from `lym gate farm start` when `gate.farm.ssh` is empty** (F6).
  - `HubOriginURL`'s no-origin refusal: reachable.
  - `listenerLeaser.Farm`'s refusal error: reachable.
  - `runFarmPair` printing the peer cause while barred: reachable.

**Findings**

- **F1 — MEDIUM, design.** Location: `_lym/plan/07-farm-server-policy.md`, "Caps" paragraph.
  - Summary: card 7 lets `grantHeads` grant a request behind a head that is at its peer's cap. But `scheduler.measure`, which the card does not target, takes a pressure reading only when the head's own slots fit (`needed := … s.queue[0].slots <= free`).
  - When the head's slots do not fit and a later request's do, `grantHeads` returns `again=true` (it has no reading). `grant` then loops on a `measure` that never takes one, so it spins or never grants.
  - Evidence: `internal/farmserve/scheduler.go:165` and lines 200–206, with the `grant` loop at 133–145.
  - Fix: add `scheduler.measure` to card 7's Edit targets and make it weigh the first request the cap rule picks.
- **F2 — MEDIUM, design.** Location: `_lym/plan/01-peer-record-and-policy.md`, `PolicyAwaitsSetup`, and `_lym/plan/03-peer-cli.md`, the `PolicyAwaitsSetup` line.
  - Summary: `PolicyAwaitsSetup` fires whenever `FarmPolicyDir` is missing. That includes a machine with no farm user and no own-user mode, which only sends runs and never needs a policy file.
  - On such a machine every `approve` and `revoke` would tell the operator to run a peer setup script that has nothing to serve.
  - The guard's intended state is a farm-user machine whose setup script has not run yet. Nothing in the cards narrows it to that.
  - Evidence: card 1 lines 94–98 and card 3 line 42.
  - Fix: give the policy write the farm-user fact, and return no write, rather than `PolicyAwaitsSetup`, on a machine that does not serve.
- **F3 — MEDIUM, design.** Location: `_lym/plan/01-peer-record-and-policy.md`, `Revoke`.
  - Summary: the farm-user branch of `Revoke`, which keeps the peer's ports in `Revoked`, has no input that selects it.
    - `Revoke(dirs Dirs, peer string)` takes no farm-user flag.
    - `Dirs` holds only directories.
    - The record keeps only the `Mode` that `serve on --own-user` sets.
    - Only `Approval` carries whether this is a farm-user machine.
  - Evidence: card 1 lines 30, 64–65, 69 and 99.
  - Fix: pass the farm-user fact to `Revoke`, and to `SetServing` for its policy write, as `Approval` does.
- **F4 — MEDIUM, design.** Location: `_lym/plan/07-farm-server-policy.md`, "Admission", and `_lym/plan/09-sender-peer-routing.md`, `newFarmPairing`.
  - Summary: the server admits a pairing by its `Peer` field, which the sender fills with its own `machinename.Name`. Nothing ties that field to the SSH key that started the server.
  - Any holder of a farm-user key can name another, approved peer and be admitted under that peer's hubs and cap.
  - The guarded fact, which peer is asking, is unauthenticated in this part. Card 7's Intent names no bound for that, and does not point to the forced command peer-ssh-entry-link builds.
  - Evidence: card 7 line 76, card 9 line 80, and `internal/gatecli/farmssh.go:298` (`restrict,port-forwarding`, no forced command).
  - Fix: state the bound in card 7's Intent: until peer-ssh-entry-link's forced command names the peer, `Peer` is a self-claim that any farm-user key can make.
- **F5 — BLOCKING, design.** Location: `_lym/plan/07-farm-server-policy.md`, `cmd/lym#farmServeOptions`, `-test-policy`.
  - Summary: the serve mode accepts `-test-policy <file>` in the production binary, and it replaces the policy file. The sender writes the farm server's argv in its start program, and the farm user's key carries no forced command.
  - So any farm-user login can start or restart the server with a policy it wrote itself, and every admission guard in card 7 is skipped.
  - Card 7's Intent states no bound for that, such as honouring the flag only with `-test-root`.
  - Evidence:
    - `internal/gatecli/pair.go:906`: the start program sets the serve flags.
    - `internal/gatecli/farmssh.go:298`: `restrict,port-forwarding` with no `command=`.
    - `cmd/lym/farm.go:289–327`: test flags are parsed in every mode, and only `-test-root` gates any of them.
  - Fix: honour `-test-policy` and `-test-policy-recheck` only alongside `-test-root`, which sets `StandIns`, and state that bound in card 7's Intent.
- **F6 — MEDIUM, consistency.** Location: `_lym/plan/09-sender-peer-routing.md`, the `startFarmOverSSH` and `runFarmStart` line.
  - Summary: card 9 says `startFarmOverSSH` refuses with `peerCause` while the peer is barred, "so `lym gate farm start` names it". But when the choice is barred, `choosePeerFarm` leaves `Farm.SSH` as it was. For a hub naming only `gate.farm.peers`, that is empty.
  - `runFarmStart` refuses earlier on an empty `cfg.Farm.SSH` and names `lym gate farm pair --ssh …`. The peer cause, with its approvals and setup script, never prints on that path.
  - Evidence: `internal/gatecli/farmssh.go:595–598`, ahead of the call at 634, and card 9 lines 64 and 77.
  - Fix: have `runFarmStart` print `peerCause` before its empty-SSH check when the choice is barred, or drop that check for a hub with `gate.farm.peers` set.

**Tool calls**

1. `grep` of `internal/farmserve/handoff.go` for `checkServable` and `join`: to check whether the handoff path re-checks a pairing. The manifest did not include `handoff.go`.
2. `grep` of `internal/gatecli` for `renderInstallProgram`, `ServeMode` and `SlotsFlag`: to confirm the sender writes the server's serve flags. The manifest did not include `pair.go` past line 320.

I created no throwaway repository.
