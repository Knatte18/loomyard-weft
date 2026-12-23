```yaml
lens: walkthrough
outcome: reported
```

Task: walk each decision's mechanism end to end on one concrete case, for round 2 of the discussion record.

**List: decision, case, purpose met**

| Decision | Case | Met |
| --- | --- | --- |
| D1 | First join of a send-only machine, then `leave`, then rejoin with kept keys | Yes on a tailnet. Over SSH the yes comes too late, see W1 |
| D2 | A lease from Neve to Septim, and one from OSL46 to Neve | Yes |
| D3 | C joins and A learns it, a learned key gets proved, C is renamed, C is reinstalled | Yes. A rename works on the connection the renamed machine dials |
| D4 | Two WSL distributions meet. A send-only WSL machine then restarts WSL. A WSL machine with no tailnet joins over SSH | First case yes. The others no, see W2 and W4 |
| D5 | OSL46 runs `join --ssh` to a joined Septim | The link forms, but the order against the yes is broken, see W1 |
| D6 | OSL46 opens sessions both ways, a tailnet sender opens a farm connection | Yes |
| D7 | R2 serves, R3 fails and is swapped back, R4 arrives. Also a signing machine whose release gate failed once | First case yes. Second no, see W3 |
| D8 | Block behind a port proxy, `--remove`, `forget` of a reinstalled machine, SSH block | Yes |
| D9 | Two senders share a pool of four | Yes |
| D10 | A Slack-approved machine links and is then named | Yes |
| D11 | C trusts no key and its only peer is a WSL farm; the same with two keys found; a join over SSH | First two yes. SSH no, see W1 |
| D12 | A hub file with the four old keys, then the unset | Yes |
| D13 | Laptop with swap, started through the unit, with and without the memory controller | Yes |
| D14 | The Windows script's last step runs `lym peer start` before the join | Yes. A later pin makes the peer setup script lacking again, as D11 says |
| D15 | Neve deploys and Septim's old service installs and restarts. Septim's farm user's server takes the share. An SSH-only pair with a farm user | Yes |
| D16 | Text only | No mechanism |

**Findings**

**W1. MEDIUM, design, `_lym/discussion/decision-record.md:171` (with 53, 333 and 335)**
- **Summary:** In a join over SSH, everything the operator says yes to comes from the command that has already changed the far machine.
- **Walk:**
  - D5 makes steps 2 and 3 one command, `lym peer admit`. It trades names, keys, roles and release keys, and it also writes the key line.
  - By D11 it may also pin the release key there.
  - The joining machine learns the far name, role and release key only from that command's answer. D1 and D11 want those shown before the yes.
  - A join answered with no therefore leaves a key line, and possibly a release pin, on the far machine.
  - This contradicts D11's "the same yes pins it" and its criterion that no peer has recorded the machine after a no.
- **Fix:** In D5, say that `lym peer admit` first only answers with the far machine's facts. It writes the key line, the peer entry and any pin only once the joining side sends the operator's yes over the same login. A login that ends before that changes nothing.
- **Evidence:** decision-record.md:53, 166-171, 333-335, 552-553. Today's approval changes only its own machine: `lymnet/peerengine/record.go:153` (`Approve`) and `pinWhenTrustingNone` at line 325.

**W2. MEDIUM, design, `_lym/discussion/decision-record.md:124` (with 147)**
- **Summary:** The minute feed starts WSL again after it stops, but nothing then points the ports at WSL's new address until the next logon.
- **Walk:**
  - The operator runs `wsl --shutdown`, or the VM idles out on a send-only machine, whose script holds none of the farm's steps that keep WSL up.
  - Within a minute the feed's `wsl.exe` call starts the distribution, which may get a new address.
  - The discovery port is pointed only when the script runs and at logon, so the proxy may lead to the old address.
  - A new WSL peer learns by dialling back, so its dial fails and it never learns this machine. On a farm the SSH port is stale too.
  - The feed also undoes a deliberate `wsl --shutdown`, which the record does not say.
- **Fix:** In D4, have each feed run compare WSL's address with the one the ports point at and point them anew when it differs. Also state that the feed keeps WSL running on such a machine.
- **Unverified:** that `wsl.exe` starts a stopped distribution here, and that the address changes. Neither was run. The code's own steps assume the address can change, since they read it at each logon.
- **Evidence:** `lymnet/peerengine/windowssetup.go`, `farmLogonCommand` (steps "read the WSL address" and "point the discovery port at WSL") and step 1 of `windowsSetupScript` (`vmIdleTimeout=-1`). `docs/gate-farm.md`, section Peers, has the operator run `schtasks` after `wsl --shutdown`.

**W3. MEDIUM, design, `_lym/discussion/decision-record.md:247`**
- **Summary:** The kept copy for a swap back can pair one release's manifest with another build's `lym`, and the farm user's login then refuses it.
- **Walk on the signing machine:**
  - It holds release R1. A deploy installs build X and the release gate fails, so R1's manifest now stands beside X's `lym`.
  - The next deploy signs R2 and keeps "the release it replaces": R1's manifest, signature and tar with X's `lym`.
  - R2 fails, the swap back sends that copy, and the login refuses it because the `lym` does not hash to the manifest's value.
  - The record has already withdrawn R2 and allows only the kept copy, so the farm stays down.
  - A receiving machine with a hand-installed `lym` meets the same case.
- **Fix:** In D7, say that a release is kept only while the installed `lym` hashes to its manifest's value, and that otherwise the earlier kept copy stays. Say that the deploy takes the copy before it installs the new `lym`.
- **Evidence:** `tools/deploy/main.go`: `installBinary` replaces `lym` before the release gate, and a failed gate or a moved HEAD returns with "lym is installed and no release is written". `lymnet/peerengine/login.go`, `LoginScript`, refuses a `lym` that does not hash to `lym_sha256`. `lymnet/lymrelease/share.go`, `Share`, already makes this check.

**W4. LOW, consistency, `_lym/discussion/decision-record.md:145`**
- **Summary:** D4 stops every new WSL machine's first join to run the Windows script, also when the script gives it nothing.
- **Walk:** A send-only WSL machine that cannot join Tailscale runs `lym peer join --send --ssh <farm>`. The join writes a script with only the status feed and the discovery port, and stops. Without `tailscale` on Windows, the feed has nothing to hand over and the discovery step returns at once. The operator has run an administrator script for nothing and must join again, though D5 promises one step. A send-only distribution with its own `tailscale` has no need of the feed either.
- **Fix:** In D4, limit that bullet to a join that needs the script: one with `--farm-for`, or one that finds its peers through the Windows host's tailnet.
- **Evidence:** decision-record.md:144-151. `lymnet/peerengine/windowssetup.go`, `farmLogonCommand`: the discovery step returns when `tailscale` is missing.

**Tool calls (1)**
- `tools/deploy/main.go` lines 50-185: my context held only a grep of it, and W3 needed the order of the install, the release gate and the signing.

No throwaway repository was created.
