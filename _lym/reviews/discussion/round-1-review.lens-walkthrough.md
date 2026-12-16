```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism step by step on one concrete case and checked whether the end state meets the decision's purpose. No throwaway repository was created.

**Decisions walked:**
- D1: lym builds `./cmd/lym` from the root, with `replace ./lymnet` and the module path `github.com/Knatte18/lymnet`. Purpose met: the internal-package rule refuses the import.
- D2: `gateslot` imports the module's farm types while the module imports no lym package. Purpose met: the cycle breaks in one direction.
- D3: a moved farm run test sends a job through the stand-in, and the contract test compares its result frames with lym's job implementation. Met.
- D4: a module package rewrites a JSON record through the module's own state owner. Met within the module.
- D5: a module test needs a farm server, so it re-executes its own test binary in a helper role. Met.
- D6: a test logs in to the container's sshd through the root-owned keys-command wrapper. Met, per the recorded experiment.
- D7: `lym gate test ./lymnet/&lt;pkg&gt;` runs that package inside the module, and a farm run provisions from both `go.sum` files. Met.
- D8: sshd asks the keys command for `lymfarm`, and the farm user's `lym` reads the policy to print key lines. **Not met**: the policy holds no peer key (finding 3).
- D9: a fresh WSL farm-user machine runs `lym peer start` and is shown the peer setup script. **Not met**: no script exists while the record names no SSH port (finding 1).
- D10: Windows reboots, the operator logs on, the logon task repoints the ports and starts the keeper. Met, though the "no root" claim differs from today's keeper (finding 5).
- D11: a fresh WSL machine with no `lymfarm` user runs `lym peer start` for the first time. **Not met**: it records own-user for good (finding 2).
- D12: the hub on the tailnet dials the Windows host's tailnet address, the port proxy reaches WSL, and the two services exchange offers. **Not met**: the farm's offer carries no SSH destination (finding 1).
- D13: neve and septim each approve the other's pending offer with a yes, and septim trusts no release key, so it pins neve's. Met. An expiry edge is finding 4.
- D14: an approval raises a peer's cap, and the server rereads the policy's caps at the next lease. Met, since the policy carries `Slots`.
- D15: the orch runs `lym peer join septim`, which names each side's lacks and the approval on each machine. Met.
- D16: a farm-user machine with no hub and a pin from D13 installs neve's verified, newer, probed release. Met.
- D17: `lym peer approve --offer &lt;token&gt;` links two machines with no peer service. Met.
- D18: docs only. Not walked.

**Findings:**

1. **BLOCKING, design.** Location: `_lym/discussion/decision-record.md`, D11 and D12 (record lines 235–265).
   - Summary: neither `lym peer start` nor discovery sets the SSH destination that a farm's offer and its peer setup script need.
   - Detail: `Offer.SSH` comes only from `lym peer offer --ssh` (stored as `Record.SSH`). `writeSetupScript` writes nothing while the record names no usable sshd port. A WSL distribution cannot read its host's tailnet address. A discovered farm therefore offers an empty destination, the hub has nothing to dial, and no peer setup script exists for D9 to run or for D11 to print. The "one start step" purpose is missed.
   - Evidence: `internal/peerengine/offer.go:44-46`, `internal/peerengine/setup.go:103-110`, `internal/peercli/cli.go:151-155`.
   - Fix: state where the destination comes from at start and on discovery, including the WSL case, which reaches it through the host's tailnet address and the proxied port.

2. **MEDIUM, design.** Location: `_lym/discussion/decision-record.md`, D11 (record lines 236 and 239).
   - Summary: the first run records own-user before a fresh WSL farm has its farm user, and later runs never change the recorded mode.
   - Detail: the farm user is created by the Windows farm setup script (`wsl -u root … useradd`), and D11 only prints that root step after its first run. The machine keeps own-user mode for good and never serves as a farm-user machine.
   - Evidence: `internal/gatecli/farmssh.go:253`.
   - Fix: decide the mode after the root steps, or let a later run move from own-user to farm-user once the farm user appears.

3. **MEDIUM, design.** Location: `_lym/discussion/decision-record.md`, D8 (record lines 174–178).
   - Summary: the keys mode prints a key line for each peer the policy approves, but the policy file holds no peer key.
   - Detail: `PolicyPeer` holds only `Name`, `Hubs` and `Slots`. Today's key lines are built from `Record.Peers[].PublicKey`, and the record lives in the operator's own state, not in the policy directory the farm user reads.
   - Evidence: `internal/peerengine/policy.go` (the `PolicyPeer` struct and `policyOf`), `internal/peerengine/setup.go:139-158`.
   - Fix: state that the policy gains each approved peer's public key. That makes the policy file the farm user's login allow-list, so state its bound as well.

4. **LOW, design.** Location: `_lym/discussion/decision-record.md`, D12 and D13 (record lines 257 and 262).
   - Summary: an expiry on one side deletes the key made for that peer, while the other side may still hold an offer, pending or about to be approved, that names that key.
   - Detail: the approval then pins a key the offering machine no longer has, or the two machines derive different pairing codes. The record does not say that a newer offer from an unapproved machine replaces its pending one, or that expiry is coordinated across the two sides.
   - Evidence: decision record D12 Bound, D13.

5. **LOW, consistency.** Location: `_lym/discussion/decision-record.md`, D10 (record line 219).
   - Summary: D10 says the logon task runs nothing inside the distribution as root, but today's keeper (`wsl.exe -u root -e sleep infinity`) and address read (`wsl -u root -e hostname -I`) run as root.
   - Detail: the record does not say they move to another user, so the claim may be read as already true of today's script.
   - Evidence: `internal/gatecli/farmssh.go:258` and `:263`.

**Tool calls:**
1. Grep for `useradd`, the keeper title and `portproxy`: to find who creates the farm user and what the Windows script runs, which my context lacked.
2. Read of `offer.go`'s `Offer` fields, `policyText` and `authorizedKeysText`: to see what an offer and the policy carry.
3. Read of `policy.go`'s `Policy` and `PolicyPeer`, plus where release keys are made: to check D8's and D14's inputs and D13's trust state.
4. Grep for `EnsureKey`'s caller, `ParseDestination` and the `--ssh` flag: to see when a machine gets a release key and how an offer's destination is set.
