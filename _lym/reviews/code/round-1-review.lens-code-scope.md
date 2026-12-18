```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to a decision in the record (D8–D11 and the two added entries).

**Per change → decision**

| Change | Traces to |
| --- | --- |
| Setup records, boot-based parked ports, key change parks old ports, no verb raises a revision (card 1) | D8, D9 |
| Policy public keys, `KeyLines`, `SyncPolicy`, `HasFarmUser` (card 2) | D8 |
| `lym farm keys` (card 3) | D8 |
| Peer setup script rewrite: drop-in, wrapper, keys check, empty `authorized_keys`, base packages, setup record | D8, D9 |
| Windows script in `peerengine`: logon task, discovery port, `peer start` last step (card 4) | D9, D10 (one departure, F1) |
| `LoginScript` refusal wording | forced by D9 |
| `sshd` kit `/usr` tmpfs, `KeysCommand`, `Binds`, held-forward test (cards 4, 5) | D8, forced test support |
| Forward recheck, `unboundedWaitFiles`, daemon-wakeups entry (card 6) | D8 |
| Peer service mode (card 7) | D11, D8 sync, Goal "Delivers" |
| User units, lingering, `UnitStarts`, systemd recordings, stand-ins and lym-files entries, `OwnFarmStartLogName` alias (card 8) | D10 |
| `peerengine.Start`, `LackingRootSteps`, `MissingPackages` move (card 9) | D9, D11 |
| `lym peer start` and the root-step notes on approve, revoke, keep-off, serve and list (card 10) | D11, D9, D8 |
| Offer destination and recorded-port refusal (card 11) | Goal's D12 clause, D11 |
| Offer result's new `ssh` key | none (F3) |
| `machine start` peer service and units, shortened `Long` (card 12) | D10, D11 |
| Hub-side Windows script removed; lacking-package line names `apt-get` (card 13) | D9 |
| Way-forward rewording (card 14) | D9, forced |
| `docs/` and `PATTERN-gate-farm` (card 15) | Goal's D18 step (one stale sentence, F2) |

**Per decision → changes**
- **D8:** cards 1–6 and the policy notes in card 10.
- **D9:** cards 1, 4, 9, 13 and 14.
- **D10:** cards 4, 8, 10 and 12.
- **D11:** cards 7, 9, 10 and 12.
- **F14 (creel mail stays):** no change asked, and no creel code is touched.
- **F15 (later root steps):** no change asked; the rerun conditions follow D9.
- **Goal extras:** peer service (card 7), D12 offer clause (card 11), D18 docs (card 15).

No decision is left unbuilt.

**Findings**

**F1. MEDIUM, `design`, `lymnet/peerengine/windowssetup.go:33` (`farmHoldTitle`, used by the logon command's "open the hold window" step)**
- The logon task's keep-alive window is titled `lym farm hold`.
- D10 (`decision-record.md:111`) says the task "opens the minimized `lymfarm SSH` window that keeps the distribution running", and card 4 (`04-root-step-scripts.md:99`) says the same title.
- No commit in the range explains the change; `docs/gate-farm.md:93` documents the new name.
- A likely reason is that step 4 of the script kills any `cmd.exe` matching `lymfarm SSH`. Step 6 runs afterwards and would reopen the window, so this does not force the rename.

**F2. LOW, `design`, `docs/gate-farm.md:406`**
- The text still says "the peer setup script of step 2 already authorized the machine's key for the farm user".
- Under D8 and D9 that script writes no key and empties `authorized_keys`. The key is authorized by the two approvals, through the policy and the keys command.
- This is a section D18's step should have updated. The migration steps at lines 394–403 also no longer name the approval that opens the login.

**F3. NIT, `scope`, `internal/peercli/verbs.go` (`runOffer`, `result["ssh"]`)**
- The offer output gains an `ssh` field that neither the record nor card 11 asks for.
- It is harmless and shows the D12 destination.

**Outside this lens, one sentence each**
- `Start` and `LackingRootSteps` name the Windows script, which creates the farm user, for an own-user WSL machine. Card 9 says so, but it sits awkwardly with D11's "keeps the token flow".
- `docs/overview.md:413-414` still describes `machinecli` and `peercli` without the peer service and without the `start` verb.

**Tool calls**
1. `grep` over `docs/gate-farm.md` and `docs/overview.md`, plus `gate-farm.md` lines 392–408: the diff showed only the changed hunks, and I needed the unchanged text for stale statements.
