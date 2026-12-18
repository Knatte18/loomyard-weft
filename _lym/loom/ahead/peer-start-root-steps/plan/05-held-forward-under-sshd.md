# Card 5 — held-forward-under-sshd

**Create:**
- `plan:lymnet/farmserve_test#TestARevokedKeysHeldForwardKeepsItsPortsParked` -> `func TestARevokedKeysHeldForwardKeepsItsPortsParked(t *testing.T)`

**Edit:**
- `lymnet/testkit/farmstart#SSHD`
- `lymnet/testkit/farmstart#StartSSHD`
- `lymnet/testkit/farmstart#buildRoot`

**Uses:**
- `lymnet/testkit/farmstart/doc.go`
- `lymnet/farmserve_test#loginMachine`
- `lymnet/farmserve_test#loginOffer`
- `lymnet/testkit/farmkit#SetupSSHD`
- `plan:lymnet/peerengine#WriteRootSteps`

**After:**
- `4-root-step-scripts`

**Intent:** D8's bound under a real sshd: a forward sshd granted outlives the key's revoke, so its ports stay parked and a key change gets other ports.

`farmstart.SSHD` gains `Binds`, container paths mapped to host directories that `buildRoot` bind-mounts, so a policy the test rewrites on the host reaches the keys mode in the container at once; the copy of `Files` stays one-time, as today.
A bound directory is the test's own, 0755, so the farm user reads it.

`TestARevokedKeysHeldForwardKeepsItsPortsParked`, tier1, in the sshd test's file: the farm machine's `Dirs` has a temp `BootIDFile` holding `boot-1` and a `SetupRecordDir` whose peer setup record, written as literal JSON, is at `KeysDropInRevision` with boot `boot-0`; its policy lies in a bound directory.
Alpha and beta are approved; sshd runs the drop-in, wrapper and login of the written peer setup script.
- Alpha holds `ssh -N -R localhost:42100:<listener>` open; alpha is approved again from a new key's offer (a key change).
  A login with alpha's old key is refused, the held connection still carries the port (`server.Dial("127.0.0.1:42100")` reaches the listener), and alpha's new ports are none of its old ones.
- Beta holds an `ssh -N -R` connection on its port; beta is revoked; a login with beta's key is refused, the held connection still carries its port, and an approval of gamma gets none of beta's or alpha's old ports.
Each expected port is a literal.
The boot rule itself is the record test's, so the test changes no boot.

**ImpactSummary:** Adds one bind option to the sshd kit, which only this test sets; no production code.
