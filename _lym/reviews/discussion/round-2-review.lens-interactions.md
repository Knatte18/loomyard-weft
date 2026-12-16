```yaml
lens: interactions
outcome: reported
```

Task: interactions lens. I checked pairs of decisions that act on the same state, then checked each acceptance criterion against the decisions it touches.

**Pairs checked**
- D4 × D7, third-party versions (one `go.mod` sets them, each module's `go.sum` provisions them): held
- D1 × D7, nested module left out of `./...` and run by the gate: held
- D3 × declared PATTERN-test-stand-ins text, job stand-in: held
- D3 × D12 and its criterion, the hub facts reader in the module's peer-service tests: **broken (F-a)**
- D4 × D5 × D6 × D7, one test-support package against the testkit scans the module inherits: **broken (F-d)**
- D5 × D6, re-executed helper roles under sshd's wrapper scripts, and the test main's leftover scan: held
- D5 × D3 contract test, lym tests importing the module's test support: held
- D6 × D8 criterion, a farm user inside the container with the keys command running as that user: held
- D8 × D9, keys-mode check before the drop-in, policy with no key, `lym peer start` rewriting the policy: held
- D8 parked ports × D9 revision moved to a new file and no longer raised by a revoke: **broken (F-b)**
- D8 × D12 and D13, approval from a pending offer writing the peer key into the policy, re-keyed offer staying pending: held
- D8 × D14, pool sum read from the policy that now holds keys: held
- D9 × D11, scripts written with a port and no host, WSL exception recording the farm-user port: held
- D9 rerun on a changed port × D11 `--ssh-port`: **broken (F-c)**
- D10 one starter through the unit × D15 `lym peer join` starting the peer service: **broken (F-e)**
- D10 × D11, pre-unit own-user server and unit enabled without a start, `RunningExit` excluded from restart: held
- D10 × D14, own-user never drains, slot drain removed from the handoff: held
- D10 × D12, discovery proxy on the tailnet address and WSL listener on the proxied address: held (the 10-minute skip leaves discovery dark until the next logon, which D10 states)
- D11 × D12, offer login user and port on a WSL distribution with no farm user ("names none"): held
- D11 strand bound × D15 strand start (only where `lym peer start` ran before): held
- D12 marks and expiry × D13 approval and D17 `--offer` (approval or `lym peer offer` removes the mark): held
- D12 two offers per name × D13 refusal and pairing code over per-peer keys: held
- D13 pin × D16 release channel (both must trust one key): held
- D2 × D8 Constraint, keys mode as a `lym farm` mode wired in `cmd/lym` with its logic in the module: held

**Findings**

F-a — BLOCKING, design, `_lym/discussion/decision-record.md:103`
- Summary: the module's peer-service tests need a stand-in for D3's hub facts reader, which lym's `hubregistry` and `configengine` fill in production. The declared PATTERN-test-stand-ins exception admits only "`lymnet`'s contract-tested job stand-in".
- Evidence:
  - D3 (`decision-record.md:96-98`) has the peer service read hub facts through an interface `cmd/lym` builds on `hubregistry` and `configengine`.
  - The D12 tier1 criterion (`:517`) has two peer services exchange offers "with the hubs D3's reader returns", inside the module, which cannot run lym's reader.
  - `pattern/PATTERN-test-stand-ins.md`: "An interface the module under test declares does not make its fake the module's own: when another module fills the seam in production, the fake simulates that module."
  - Declared text (`:540`) names only the job stand-in.
- Fix: either widen the declared PATTERN-test-stand-ins text, and D3, to the hub facts reader's stand-in, held by a contract test against lym's reader as the job stand-in is; or have the module's peer-service tests take hub facts only through a test that runs in lym.

F-b — BLOCKING, design, `_lym/discussion/decision-record.md:230`
- Summary: D9 stops a revoke raising the setup revision and moves the applied revision to a new file. `dropAppliedRevokes` still compares each revoked entry's `Setup` with the old `setup-applied` count. So on a machine whose root step predates D8, a revoke's entry is stamped with a revision the old applied file has already reached, and its ports are freed at once. That breaks D8's "Until that root step has run the ports stay parked as today" (`:201`) and its criterion (`:503-504`).
- Evidence:
  - `internal/peerengine/record.go:333-334`: `Revoke` does `next.Setup++` and stamps the entry with it.
  - `record.go:182-185`: the same for a narrowing approval.
  - `internal/peerengine/setup.go:83-101`: an entry is freed when `entry.Setup <= applied`.
  - `setup.go:243-302`: `renderSetupScript` writes `revision=record.Setup` to `PeerSetupAppliedName`.
- Consequence: the old root-written `authorized_keys` still grants the revoked key `permitlisten` on those ports. A new approval can then hand those ports to another peer while the revoked peer can still listen on them.
- Fix: in D8, state what a revoke or narrowing approval stamps its entry with, and which applied file it is compared against. For example, keep entries parked until the new applied revision reaches the one that installs D8's drop-in, then free them all.

F-c — MEDIUM, design, `_lym/discussion/decision-record.md:232`
- Summary: D9's rerun rule and its criterion (`:509`) compare the needed SSH port with "the applied one". Yet D9 has each script record only "the revision it carries" (`:228`), and no decision records the port a script applied, for either the peer setup script or the Windows script.
- Evidence: `decision-record.md:228-233` and `:509`; `setup.go:296-300` writes only the revision to the applied file.
- Fix: in D9, state that each script records the port it applied beside its revision, and where the Windows script records its own.

F-d — MEDIUM, design, `_lym/discussion/decision-record.md:121`
- Summary: D4 and D5 make one test-support package the module's counterpart of `internal/testkit/<kit>/`. That one package then holds the farmkit and releasekit support, the starter of re-executed helper roles (the `lymbin.StartFarm` counterpart) and D6's sshd container, which runs `sshd`, `newuidmap` and `newgidmap`. D7 (`:171-172`) runs the testkit scans over `lymnet/` with D4's counterparts as owners.
- Conflict: lym's testkit rule bans `os/exec` in every kit but `lymbin` and `tmuxkit`, and bans importing those two so the exemption cannot spread. With the starter and the plain support merged into one package, the scan either fails the package or exempts all of it. The record does not say which.
- Evidence:
  - `pattern/PATTERN-test-isolation.md`, Testkit bullets: "No non-test file under `internal/testkit/` imports `os/exec`…" and the `lymbin` exemption ("Banning its import keeps the kit-on-kit exemption from handing another kit a transitive `go build`").
  - `decision-record.md:121-122`, `:140`, `:150-155`.
- Fix: in D4 and D5, say which module test-support files may start processes, as the counterpart of the `lymbin` and `tmuxkit` exemptions, and how D7's testkit scans apply that rule. Alternatively, split the starter from the plain support.

F-e — MEDIUM, consistency, `_lym/discussion/decision-record.md:405`
- Summary: D15 has `lym peer join` start the peer service when it is down. D10 makes the unit the one starter only for "`lym peer start` and `lym machine start`" (`:257`). So a join under a strand can start a peer service outside its `Restart=always` unit (`:258`), and the unit later starts a second one on the same discovery port.
- Evidence: `decision-record.md:257-258` and `:405-406`.
- Fix: in D10, name `lym peer join` among the verbs that start the peer service only through its unit where one exists, and add it to the D15 criterion.

Tool calls:
1. grep of `internal/peerengine/record.go` for `Setup++` and `RevokedPeer` stamping. My context held `dropAppliedRevokes` but not which verbs raise the revision and stamp revoked entries.

I created no throwaway repositories.
