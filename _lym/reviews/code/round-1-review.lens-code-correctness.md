```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I ran the changed functions and branches step by step on concrete inputs and checked their results.

**Functions and branches, the case I ran, and the result**

- **`senderTented` (`tenting.go:80-106`):**
  - A strand sender on Linux in the daemon's network namespace. `resolveSender` makes a strand sender only from a found pane (`identity.go:71-77`), and `senderTented` calls `paneOfPeer` again on the same strands, so `pane` is never nil here.
  - Each case gives the right result:
    - With a nil `Tenting`, the sender is untented.
    - When `StrandTented` fails, the sender counts as tented and a warning is logged.
    - An orch with `hubOn: true` and an untented launch record reads untented, which is what the goal asks for.
  - The removed warning for an unreadable switch is not needed: the switch no longer decides whether a sender is tented, and `placementChecked` still reads `err != nil` as "check this sender".
- **`placementChecked` (`server.go:319-333`):**
  - An untented strand on a hub with tenting on: checked. Correct.
  - Tenting off: not checked. Correct.
  - Switch unreadable: checked. Correct.
  - With a nil seam, nobody is checked. Correct.
  - The untented orch: before the change the switch made it tented, so it was already checked. Reed writes an identity record on every add (`reedengine/strand.go:441` → `writeStrandIdentityLocked`, `reedengine/identity.go:116-131`), so the orch keeps its record and placement passes. Nothing new is checked or refused. Correct.
  - A tented session that renames its strand to an untented one is caught by the identity records while tenting is on. Correct.
- **`tentedReceiverWayForward`, non-orch receiver:** the text matches the old `must %s, then post it again`. Correct.
- **`tentedReceiverWayForward`, sender is `ly:orch`:** gives the relaunch outside tenter. Correct.
- **`tentedReceiverWayForward`, a strand or numbered orch `ly:orch-2` sends to `lt:orch`:** names a post to `ly:orch`, which `takesTentedMail` accepts (`tenting.go:175-178`). Correct.
- **`tentedReceiverWayForward`, a program sender in a tented orch's pane:** this case is the LOW finding below.
- **`DeliverMachine` drop (`machineinbound.go:146-147`):**
  - Sender `osl::zz:orch` gives shortname `zz` and sender `zz:orch`, so the relaunch branch runs. Correct.
  - The receiver is always an orch here because of the `isHubOrchName` check at line 73, so the non-orch branch cannot be reached. Correct.
  - Dropping the old prefix `on the receiving machine,` loses nothing, since the orch branch names the sender's side.
- **`noticeReturnedLocked` (`outbound.go:165-167`):** shortname `s.geom.Shortname` with `from = sent.From` is the sending hub, which is the right input. Correct.
- **`refuseTentedInject` (`tenting.go:188-194`):**
  - A tented program's remote-control command into the hub's untented orch names `lym creel post &lt;orch&gt; "&lt;text&gt;"`. A post can carry the ask for the command, so this works.
  - A strand's command into its own session is still skipped at `verbs.go:1058`.
  - A tented receiver still passes through `refuseTentedReceiver`.
  - Correct.
- **`refuseTentedInject` call site (`verbs.go:1059`):** it now takes two arguments. No other caller exists (grep). Correct.
- **Tests:**
  - **Orch row:** `tentingFake{hubOn: true}` with the default `placedAs(orch)` delivers. This row needs the fix to pass. Correct.
  - **Cross-hub `rcvOrch` row:** sending `alpha` is tented, so the notice holds `lym creel post ly:orch "&lt;text&gt;"`. Correct.
  - **`TestStore_TentedMachineMail` assertion:** it only checks the untented-orch case. Correct.

**Findings**

1. **LOW, design. A tented program sender can be pointed at a tented orch.**
   - **Location:** `internal/creelengine/tenting.go:143-153` (`tentedReceiverWayForward`).
   - **Case:** a program or EXTERNAL sender is tented because it runs in the pane of `ly:orch`, whose launch was tented. It posts across hubs to `lt:orch`.
   - **What happens:** its name is `ly:LOOM`, not `ly:orch`, so the notice tells it to post to `ly:orch`. That orch is tented itself, so carrying the mail on is refused again. Only that second refusal names the real fix, relaunching `ly:orch` outside tenter.
   - **Why it matters:** the text claims the hub's orch "takes a tented sender's mail" and can carry it. That is true of the post, but not of the relay when the orch itself is tented.
   - **Evidence:** `tenting.go:148`, where the sender is compared by name only, and `tenting.go:96-105`, where a program in a tented orch pane is judged tented.

No other function or branch gave a wrong result, swallowed an error or left state inconsistent.

**Tool calls**

1. Grep for the writers of strand identity records: my context lacked whether an orch's pane gets a record, which decides whether `placementChecked` would refuse the untented orch.
2. Read `reedengine/identity.go:95-140` and grepped the record writer's callers: to confirm `writeStrandIdentityLocked` runs on every reed add (`strand.go:441`).

I created no throwaway repository.
