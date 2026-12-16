```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked each pair of decisions that act on the same state.

**Pairs checked**
- D4 × D7 (module dependency versions; provisioning from two `go.sum` files): broken.
- D4 × D5 × D7 (counterpart owners; the module's test main and tier check; repository-wide scans over `lymnet/`): broken.
- D8 × D9 (revoke frees ports at once; machines still on an older root step): broken.
- D8 × D9 (keys command runs the farm user's `lym`; "a root step never executes a file the farm user can write"; never-root constraint): broken, because the `AuthorizedKeysCommandUser` is unnamed.
- D11 × D11 bound × D15 (first `lym peer start` under a strand records the mode and writes units): broken.
- D15 × D11 × D10 (`lym peer join` starts a peer service that is down): broken, low.
- D12 × D13 (pending offers keyed by a machine name the offer claims itself; approve takes "the pending offer for that machine"): broken.
- D12 expiry × D17 (expiry removes "the key made for it"; the token flow uses the same per-peer key file): broken.
- D13 × D16 (pin on yes; install only against the trusted key; neither machine holds a release key): broken, low.
- D8 × D14 (policy written directly; pool sum read from the policy at every lease): held.
- D9 × D13 (packages approved with the yes; root step reruns for a missing approved package): held, since the Open risk already raises it.
- D10 × D11 (units become the one starter; `peer start` and `machine start` go through them): held.
- D10 × D12 (WSL discovery port proxy repointed at logon; the distribution listens on its own address): held.
- D9 × D10 (Windows script written by the farm machine's own `lym`; logon task repoints both ports): held.
- D2 × D16 (`lymrelease` in the network layer; the farm layer uses it; the peer service carries releases): held.
- D3 × D12 × D13 (hub facts reader feeds offers and the approval display): held.
- D9 × D16 (farm user's server updated only by the root step or a farm-link swap; keys mode served by it): held, through "a `lym` whose setup needs a later revision names the root step".
- D5 × D6 (no module test builds `lym`; sshd wrappers re-execute the test binary): held.
- D1 × D7 (`replace ./lymnet` inside a farm run of the tree): held.
- Acceptance D8 "revoke frees its ports at once" × D9 older root step: broken, same as the D8 × D9 revoke finding.
- Acceptance D12 "drop the oldest" × D12's bound: held, though the criterion settles a policy D12 leaves unstated.
- Constraint "never-root … D8's keys command and D9's root steps state how" × D8: broken, same as the `AuthorizedKeysCommandUser` finding.

**Findings**

1. MEDIUM · design · `_lym/discussion/decision-record.md` D4/D5/D7
   - Summary: D7's scans over `lymnet/` apply only D4's list of counterpart owners. That list leaves out the concerns D5 introduces: the tier check that stands in for `tiergate.Require`, the test main that stands in for `tmuxkit.Main`, the test-support package outside `internal/testkit/&lt;kit&gt;/`, and a farm server started by re-execution rather than through `lymbin`. The PATTERN-test-speed and PATTERN-test-isolation scans would then fail on every module test package, or would have to skip the module, which D7 forbids.
   - Evidence: decision-record.md D4 (line 114), D5 (lines 125–131), D7 (line 161); `pattern/PATTERN-test-speed.md` ("Every `Test`… opens with `tiergate.Require`", enforced by `cmd/lym/tiertags_test.go`); PATTERN.md line 81 (PATTERN-test-isolation, "`tmuxkit.Main` … one `internal/testkit/&lt;kit&gt;/` … a farm server started only through `lymbin`").
   - Fix: add the test concerns to D4's counterpart list.

2. MEDIUM · design · decision-record.md D8 × D9
   - Summary: D8 says a revoke frees its peer's ports at once and the setup revision no longer gates it. On a machine whose root step predates the keys command, sshd still reads the old root-written `authorized_keys`. The revoked peer's key line with its `permitlisten` ports stays live until D9's root step reruns. Today's `dropAppliedRevokes` holds revoked ports until the applied revision for exactly this reason, and the record drops that hold without a bound for the older-root-step case.
   - Evidence: decision-record.md lines 180–181; `internal/peerengine/setup.go:80-99` (`dropAppliedRevokes`) and `setup.go:283-290`, where the script writes `authorized_keys` from the record.
   - Fix: keep the revision gate until the applied revision includes the keys command.

3. MEDIUM · design · decision-record.md D8 (with D9's bound and the never-root Constraint)
   - Summary: D8 never names the `AuthorizedKeysCommandUser`, yet the wrapper "runs the farm user's `lym`", a binary in the farm user's own 0700 install directory.
     - If the command user is root, sshd as root executes a file the farm user can write at every login. That breaks D9's bound "a root step never executes a file the farm user can write" and PATTERN-gate-farm's never-root clause, which the Constraints line says D8 keeps.
     - D8's bound ("the farm user cannot write the policy") quietly assumes the command reads as the farm user.
   - Evidence: decision-record.md lines 172–176, 205, 353; `internal/peerengine/setup.go:271-273`, where the install directory is owned by the farm user with mode 0700 and the server is installed through `runuser`; `setup.go:164-176`, where today's drop-in has no keys-command user.
   - Fix: name the farm user as the `AuthorizedKeysCommandUser` and state it in the bound.

4. MEDIUM · design · decision-record.md D12 × D13
   - Summary: D12 records each met peer's offer as pending under the machine name the offer claims, and D13's `lym peer approve &lt;machine&gt;` takes "the pending offer for that machine".
     - Nothing says what happens when two tailnet members offer under one name that is not yet approved: replace, keep both, or refuse.
     - D12 only covers an approved name with other keys.
     - With "drop the oldest" at the cap, a later impostor offer can push out the genuine one, so the pairing code is the only guard. D13 gives that code no stated length or strength.
   - Evidence: decision-record.md lines 257, 260–262, 273–277, 398.
   - Fix: state how pending offers are keyed and what happens on a name collision, and give the pairing code's length.

5. LOW · design · decision-record.md D12 × D17
   - Summary: D12's expiry "removes the key made for it", but the per-peer key file is keyed only by the peer's name and is shared with `lym peer offer`'s token flow.
     - Suppose an operator hands out a token for that peer while a discovery-made pending offer is waiting.
     - When the offer expires, the key that token carries is deleted, and the later `lym peer approve --offer` links against a key that no longer exists.
   - Evidence: `internal/peerengine/offer.go:151-185` (`peerKeyFileName`, `ensurePeerKey` keyed by peer name); decision-record.md lines 257, 262, 330.
   - Fix: say how expiry tells a discovery-made key from one a token handed out.

6. MEDIUM · consistency · decision-record.md D11 (with D15)
   - Summary: D11 has its first run record the serving mode, write the D10 units and enable lingering, and says it runs under a strand so an orch can take it. D15 sends the other machine's orch to run it on a fresh machine. Yet D11's bound says "under a strand it only starts what the operator's record already allows", and on a first run there is no record. The bound contradicts the first-run path the orchs are meant to take.
   - Evidence: decision-record.md lines 236–240, 244, 312.
   - Fix: bound what a first run under a strand may record and write.

7. LOW · consistency · decision-record.md D15 × D11/D10
   - Summary: D15 "starts the peer service here when it is down" without requiring that `lym peer start` has run. On a machine with no recorded mode and no unit, this bypasses D11's one start step and D10's rule that the process starts only through its unit. D11 explicitly limits `lym machine start` to "once `lym peer start` has run"; D15 has no such limit.
   - Evidence: decision-record.md lines 222, 241, 310.
   - Fix: limit D15's start to machines where `lym peer start` has run.

8. LOW · consistency · decision-record.md D4 × D7
   - Summary: D4 says the module uses third-party modules "at the versions lym's `go.sum` holds". D7's rationale says "the module's selected versions may differ from the root's", which is its reason for provisioning both `go.sum` files. The two statements contradict each other.
   - Evidence: decision-record.md lines 116, 168.
   - Fix: settle one of them.

9. LOW · design · decision-record.md D13 × D16
   - Summary: D13 accepts an offer with no release key. If a farm-user machine that trusts none approves a hub machine that also trusts none, nothing is pinned. D16's purpose then silently fails: the operator's `lym` on that machine never takes deploys, and no message says why.
   - Evidence: decision-record.md lines 278, 283–284, 322–324; `internal/lymrelease/trust.go:16-37`, which reports false and takes part in no releases.
   - Fix: say what the operator sees in that case.

**Tool calls**
- Read `sshdDropInText` and `peerengine/offer.go`'s `ensurePeerKey`, to check whether the drop-in names a keys-command user and whether the per-peer key file is shared with the token flow. My context showed neither function body.

I created no throwaway repository.
