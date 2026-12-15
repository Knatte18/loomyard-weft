---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/farmdoc.go:14
    summary: The gatecli package doc still says pair takes only the destination a record keeps, and that the background pairing waits for a record that keeps one, which the name fallback made false.
    fix: "In internal/gatecli/farmdoc.go, rewrite line 14 so pair takes the destination the farm machine's record names: the one it keeps, or for a record that keeps none, the one its directory name carries. On line 15 change \"keeps a destination\" to \"names a destination\", and on line 96 change \"record keeps its SSH destination\" to \"record names its SSH destination\"."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmcore/listener.go:43
    summary: The JoinFacts.MachinePaired and JoinDue doc comments still say the farm machine keeps its SSH destination, though the fact now comes from a record that may only name it through its directory name.
    fix: In internal/farmcore/listener.go, change "keeps its SSH destination" to "names its SSH destination" in the MachinePaired field comment (line 43) and in the JoinDue doc comment (line 50), matching the joinFarmInBackground doc the diff already changed.
  - id: F3
    severity: LOW
    class: decision
    origin: lens:code-correctness
    location: internal/gatecli/farmmachine.go#nameDestination
    summary: An older record first paired through an ssh config alias yields a name destination that drops the alias's IdentityFile and ProxyJump, and the background join can then re-pair with a different key without the operator.
    fix: "The directory name keeps only the resolved host and port, so no change to nameDestination can recover an alias. Choose one: accept the gap, since the pairing's probe then names the untrusted key and `--ssh <alias>` restores it; or name the limit in the nameDestination doc comment, one sentence saying a destination from the name connects with this machine's ssh settings for that host and port, not those of an alias the first pairing used."
---

### [MEDIUM] Package doc still describes the record-only destination rule

**Location:** `internal/gatecli/farmdoc.go:14`

**Issue:** Lines 14–15 say pair takes the destination the record keeps and refuses when no record keeps one. Line 96 says the background pairing runs once a record keeps its SSH destination. After `farmmachine.go:181`, a record with no `ssh` field names the destination its directory name carries, so these three sentences misstate what the diff changed. Confirmed by reading `farmdoc.go:8-18` and `:92-98`.

### [LOW] farmcore join docs still say "keeps"

**Location:** `internal/farmcore/listener.go:43`

**Issue:** `MachinePaired` is fed from `pairedFarmDestination` (`farmssh.go:722`), whose rule the diff widened. The diff rewrote the matching phrase in `joinFarmInBackground`'s doc but left the field comment at line 43 and the `JoinDue` doc at line 50.

### [LOW] Name destination loses an alias's ssh settings

**Location:** `internal/gatecli/farmmachine.go#nameDestination`

**Issue:** `farmMachineDir` (`farmmachine.go:52-55`) names the directory from the `ssh -G` resolved host and port. For a record paired through an alias, `ssh://lymfarm@<host>:<port>` resolves without the alias's identity files or jump host. `writeFarmMachineSetup` (`farmmachine.go:120`) then records whatever key that resolution offers. The failure is recoverable and limited to alias-paired records that predate the `ssh` field. The goal asks for the name fallback, so whether to accept this is the author's call.

## Rejected

- Hard-coded farm user in `nameDestination`: `resolveSSHTarget` (`farmssh.go:131`) refuses every user but `lymdirs.FarmUserName`, so every pairing that wrote a record logged in as that user, and the name cannot carry another.
- Name parse mismatch for dashed, trailing-dash or trailing-dot hosts: the greedy host group splits at the last dash, matching `farmMachineDir`'s `host + "-" + port`. A name with a replaced character, an empty part or a non-numeric port returns `""`, never a wrong destination.
- Write side missing: `writeFarmMachineSetup` already sets `machine.SSH` at every pairing (`farmmachine.go:120`), so the goal's recording half needs no change.
- Background join now firing for older records: that is the goal's own outcome, and `joinFarmInBackground`'s doc was updated with it.
- Test cases: the two new rows in `TestWriteFarmMachineSetup` pin the fallback and its IPv6 refusal. No existing test covers either, and the IPv4 row fails without the fix. They extend the existing broad test, as test economy asks.
- `nameDestination` re-parses the name beside `pairedFarmMachine.host()` and `port()`: the character check needs its own match, and the copy is small. No repository rule names the directory name as a sole-parser format.
- Merge danger `two-way`, blast radius `farm`: the diff changes no record format, setting meaning or outward push, and touches only farm pairing.
