---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: docs/research/peer-machines-live-trial.md:28
    summary: Faults 1 and 2 report the documented re-approve of an already-approved peer as lym faults, and the claim that Septim approved through tailnet discovery contradicts the code and the report's own printed output, which has no pairing_code.
    fix: "In docs/research/peer-machines-live-trial.md, rewrite faults 1 and 2 (lines 28-34) and the step 2 text after its table (lines 66-72). Say that neither approve printed `pairing_code`. Say that a token-less approve with no prompt therefore took the path that changes an already-approved peer's hubs and slots (internal/peercli/verbs.go:318-321; docs/gate-farm.md:193-196, 394), not the discovery path approvePending, which always shows the code and adds pairing_code (internal/peercli/approve.go:100, 118). Say that this path takes no hub without --hubs and resets the cap to 1 without --slots, which fits pool_slots 1 against the 8 slots Septim served before. Drop the clause 'Septim's through tailnet discovery with no offer token'. Keep as an open gap only what the code does not document: that the hub-dropping re-approve warns of nothing, while gate-farm.md:394 documents the drop. Fix the count on line 27 to match. Then update the preamble outcome (lines 7-11) and the index entry's outcome at docs/research/README.md:298 so neither names the missing pairing-code prompt as a fault. Unverified: whether Neve and Septim were already in each other's records before step 2. Write that as the reading the output supports, not as observed."
  - id: F2
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: docs/research/peer-machines-live-trial.md:45
    summary: Step 1 and the WSL2 checks leave items the board entry says to record unrecorded, without stating them as not run or not captured.
    fix: "In section '### 1.' of docs/research/peer-machines-live-trial.md, add one line for each item the board entry asks for, either as recorded or as not run or not captured. The items: the root steps Septim's `lym peer start` named, by name; whether Neve's named any, and whether each machine's `lym peer start` was run again until it named none; that Septim's own-user start probe was not run, since Septim serves farm-user, so none of its named checks is recorded; and what `uname -r`, `lym machine` and `lym machine start` printed on Septim, or that their output was not captured. Write only what the operator's relayed output holds. Where it holds nothing, say not captured."
  - id: F3
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: docs/research/peer-machines-live-trial.md:58
    summary: Step 2 records only Neve's join, no offer beyond 'named no host', and only 'listed neve' for Septim's peer record, without stating the rest as not run or not captured.
    fix: "In section '### 2.' of docs/research/peer-machines-live-trial.md, add what Septim's `lym peer join neve` said each side lacks, or that it was not run. Add which side ran `lym peer offer` and what the offer named, or that no offer was run or captured. Add Septim's `lym peer list` entry for neve with its slots, hubs, link and mail state, or that only the name was captured. Write only what the relayed output holds, and say not captured where it holds nothing."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/peer-machines-live-trial.md:25
    summary: The Result says sshd's drop-in held on both machines, but only a farm-user machine writes a drop-in, and Neve serves own-user on port 22.
    fix: "In docs/research/peer-machines-live-trial.md line 25, say the drop-in held on Septim, the farm-user machine. Neve, in own-user mode on port 22, has none (lymnet/peerengine/doc.go:58-59, lymnet/peerengine/start.go:19)."
  - id: F5
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: docs/research/peer-machines-live-trial.md:25
    summary: The board entry names the forced commands and permitlisten lines as pieces to prove, but the report shows only that the link came up and says the authorized_keys lines held, which proves no restriction.
    fix: "In docs/research/peer-machines-live-trial.md, change line 25 to say only that the link's authorized_keys lines admitted the link. Then add a sentence after the step 1 text at lines 54-56: the forced commands and permitlisten restrictions were not exercised, since no call tried a command or a forward outside them. Write this only if the relayed output holds no such check; if it does, record it instead."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/peer-machines-live-trial.md:34
    summary: "'Septim's offer token named no host' is listed under a fault, but a WSL distribution's token names no host by design, and discovery fills the host in."
    fix: "Remove line 34 from fault 2 in docs/research/peer-machines-live-trial.md. If the offer stays recorded, put it in step 2 and note that a WSL token names a login and port and no host by design (docs/gate-farm.md:183; lymnet/peerengine/offer.go#WithHost)."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: docs/research/peer-machines-live-trial.md:35
    summary: Fault 3 calls the swap check WSL-only, but the no-swap check guards a run's in-memory files on any machine; only its way forward names WSL settings.
    fix: "In docs/research/peer-machines-live-trial.md fault 3 (lines 35-38), say that the interop check is WSL-only, and that the swap check's way forward is WSL-only too, naming .wslconfig (lymnet/farmserve/probe.go#probeSwaps, #probeInterop). Do not call the swap check itself WSL-only. Change the summary line in the preamble outcome (line 8) and at docs/research/README.md:298 to match."
  - id: F8
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: docs/research/peer-machines-live-trial.md:82
    summary: The cap allows one gate call per step and no repeats, but step 3 made two calls, and the report never says the cap was crossed or why.
    fix: "In section '### 3.' of docs/research/peer-machines-live-trial.md, after the second call's line, add a sentence: the repeat crossed the cap's one gate call per step, made because the first call was refused before it ran any test."
  - id: F9
    severity: LOW
    class: consistency
    origin: handler
    location: docs/research/peer-machines-live-trial.md:71
    summary: The committed report holds Septim's tailnet address, a machine-specific detail that adds nothing to the finding.
    fix: "In docs/research/peer-machines-live-trial.md line 71, replace `ssh://lymfarm@100.106.191.82:2222` with `ssh://lymfarm@<Septim's tailnet address>:2222`."
  - id: F10
    severity: NIT
    class: consistency
    origin: handler
    location: docs/research/peer-machines-live-trial.md:97
    summary: "'The call ran no test, so the refusal names a way forward' gives a cause that does not follow: running no test is not why the refusal names a way forward."
    fix: "In docs/research/peer-machines-live-trial.md line 97, write: 'The call ran no test and its refusal names a way forward, but not the revoke as its cause:'."
---

### [BLOCKING] Faults 1 and 2 misread the documented re-approve path

**Location:** `docs/research/peer-machines-live-trial.md:28`

**Issue:** `runApprove` sends a token-less approve to `approvePending` unless the peer is approved already and has no pending offer (`internal/peercli/verbs.go:318-321`).
`approvePending` always asks for a yes with the pairing code and adds `pairing_code` to the result (`internal/peercli/approve.go:100`, `:118`).
None of the step 2 outputs the report prints holds `pairing_code`, so both approvals took the change path for an already-approved peer.
On that path, an approve without `--hubs` takes no hub, and one without `--slots` resets the cap to 1, as `docs/gate-farm.md:193-196` and `:394` document.
The report instead puts Septim's approve "through tailnet discovery with no offer token", and the index carries the missing prompt as an open fault.

### [BLOCKING] Step 1 records leave asked items unsaid

**Location:** `docs/research/peer-machines-live-trial.md:45`

**Issue:** The board entry asks for each root step named, a run of `lym peer start` until it names none, Septim's own-user probe with each named check, and the `lym machine start` check before any peer step.
The report names no root step, never says whether the starts were run again, and implies without stating it that the own-user probe never ran on Septim.
It also gives no output for the `uname -r` and `lym machine` stand-ins.

### [BLOCKING] Step 2 records leave asked items unsaid

**Location:** `docs/research/peer-machines-live-trial.md:58`

**Issue:** Only Neve's join is recorded.
The offer appears only as "named no host".
Septim's peer record is only "listed `neve`", while Neve's is given in full.
None of these gaps is stated as not run or not captured.

### [MEDIUM] The drop-in is claimed for both machines

**Location:** `docs/research/peer-machines-live-trial.md:25`

**Issue:** The drop-in belongs to farm-user mode alone (`lymnet/peerengine/doc.go:58-59`).
Neve serves own-user on port 22, per the report's own step 1 table.

### [MEDIUM] Forced commands and permitlisten are claimed as held, not shown

**Location:** `docs/research/peer-machines-live-trial.md:25`

**Issue:** A working link shows that the `authorized_keys` lines admit it, but not that the forced commands and `permitlisten` lines refuse anything else.
The board entry names both as pieces the trial proves.
The report says nothing of them being exercised, though it does say so for the subordinate ids and the mask.

### [LOW] The offer's missing host is filed under a fault

**Location:** `docs/research/peer-machines-live-trial.md:34`

**Issue:** `docs/gate-farm.md:183` documents a WSL token with no host, which discovery fills in through `Offer.WithHost`.

### [LOW] The swap check is called WSL-only

**Location:** `docs/research/peer-machines-live-trial.md:35`

**Issue:** `probeInterop` is a WSL setting, and `probeWindowsDrives` passed on Neve.
`probeSwaps` refuses any swap, since a run's files live in memory.
Only its way forward is WSL-specific, and the filed entry `farm-probe-wsl-only-on-wsl` leaves that choice open.

### [LOW] Step 3's repeat crosses the cap unsaid

**Location:** `docs/research/peer-machines-live-trial.md:82`

**Issue:** The cap reads one gate call per step and no repeats, but step 3 made two calls, at 10:14:37Z and 10:16:03Z.
The report records both but does not say the repeat crossed the cap.

### [LOW] A tailnet address is committed

**Location:** `docs/research/peer-machines-live-trial.md:71`

**Issue:** `100.106.191.82` is a machine-specific address that adds nothing to the finding and goes stale with the tailnet.

### [NIT] Step 4 gives a cause that does not follow

**Location:** `docs/research/peer-machines-live-trial.md:97`

**Issue:** The sentence gives running no test as the reason the refusal names a way forward.

## Rejected

- No code-correctness finding exists: the diff changes no code, as that lens reported.
- The research-preamble test at `cmd/lym/researchpreamble_test.go` runs at tier 0, and the diff leaves it unchanged, so the `## Changed tests left unrun` list rightly names none. Whether it passes is the verify gate's to decide.
- The index entry's placement, at the end of the gate section in date order, its `- [name](path)` shape and its `open;` opening fit `docs/research/README.md:11-40`. The slug `farm-probe-wsl-only-on-wsl` exists on the board.
- The quoted refusals agree with `lymnet/farmlisten/state.go:169`, `lymnet/farmserve/peers.go:98` and `lymnet/farmlisten/deploy.go:459`. The revoke note paraphrases `internal/peercli/verbs.go:424`. `default_slots` 1 and 2 agree with `DefaultSlots` at 8 threads per slot.
- Step 3's flags and machine roles match the board entry. Step 4 records the call, its time and its refusal, and says what it left unproved, as the superseding `Added after Discussion` entry asks.
- Naming lym in the report is no tooling-name breach, since lym is the repository's own subject. The `by` field follows the index's own example.
