---
verdict: BLOCKING
findings:
  - id: F26
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:96
    summary: "D3 says the module's tests need two stand-ins, but the moved farm and release tests also need lym's language-table facts and an answer to lym's release probe, which the declared PATTERN-test-stand-ins text does not except"
    fix: "Settle every input the module's tests take from lym, and make D3, D5, the criteria and `## PATTERN changes` agree. (1) Language facts: farmkit.ListenerOptions and the farmlisten and farmserve tests pass `langtable.Shipped()`, which the module cannot import. Either add a stand-in of named language fact sets in the module's test support, with a `tier0` contract test in lym that compares each set with what cmd/lym builds from `langtable.Shipped()`, or move the tests that need shipped rows into lym. State in D3 who declares the toolchain and dependency kind names inside the module, and add a criterion that a lym test holds the module's kind registries to `langtable.ToolchainKinds()` and `langtable.DependencyKinds()`, as TestKindRegistries_CoverEveryDeclaredKind in internal/farmserve/language_test.go does today. (2) Release probe: releases are probed with `lym quarry probe`, and D5 builds no lym in module tests. Either keep the tests that install or push a release, D16's criterion among them, in lym with lymbin, or declare a probe stand-in held by a lym contract test. (3) For any stand-in added, reword the PATTERN-test-stand-ins bullet to `save lymnet's contract-tested stand-ins for lym`, which is shorter than the current wording. (4) D3's job stand-in runs a job's commands, and the plain test-support package is under the `os/exec` ban: state that it lives in the starter package and add job commands to D4's list of what that package starts."
  - id: F27
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:189
    summary: "D8 parks ports only on a revoke or a narrowing approval, so a re-approval that replaces a peer's key keeps the same ports while a connection authenticated with the replaced key can still hold their listeners"
    fix: "In D8, treat an approval that changes an approved peer's public key as a revoke of the old key: park all the peer's earlier ports under the same boot rule and pin new ports for every hub, the unchanged origins included (pinHubs in internal/peerengine/record.go keeps them today). State this in D8's Bound. Extend the D8/D9 `tier1` criterion: a peer approved again with a new key gets other ports than those the old key's `ssh -N -R` connection holds."
prior:
  - id: F19
    status: resolved
  - id: F20
    status: resolved
  - id: F21
    status: resolved
  - id: F22
    status: resolved
  - id: F23
    status: resolved
    answer: "The boot stamp and the new revision file cover revokes made before the drop-in's root step and entries an earlier build wrote."
  - id: F24
    status: resolved
  - id: F25
    status: resolved
---

### [BLOCKING] The module's tests need more of lym than the two declared stand-ins

**Location:** `_lym/discussion/decision-record.md:96`

**Issue:** D2 moves the farm layer, the listener's provisioning, the peer service and the release channel into a module that imports nothing of lym.
D3 hands the module "language rows' farm facts by kind" as data and names two stand-ins, job and hub facts.

- The moved tests read the shipped language table: `internal/testkit/farmkit/farmkit.go` builds listener options with `langtable.Shipped()`,
  and the lock-file, provisioning, state and language tests of `farmlisten` and `farmserve` do the same.
  In the module they would hand-write those rows, which the declared text forbids.
  The kind registries are keyed on `langtable.ToolchainKind` and `langtable.DependencyKind`,
  and the record names neither where the module declares its kinds nor what holds them equal to lym's (PATTERN-language-table).
- A release is probed by running `lym quarry probe` (`internal/lymrelease/probe.go`).
  Today's release tests build lym for it, and D5 forbids that in the module, so a helper role would have to answer in lym's place.

D3's criterion that the moved farm run tests pass "with what they assert unchanged" cannot be met without one or the other.
The job stand-in also has no home since the test support split in two: it starts processes, and the record gives neither package that job.

### [BLOCKING] A replaced key keeps its listener on the ports the new approval uses

**Location:** `_lym/discussion/decision-record.md:189`

**Issue:** D8 rests its parking on the fact that an `ssh -N -R` connection keeps its listener whatever the policy says later.
A re-approval under the same name with a new key, which D12 holds as pending until the operator approves it, revokes the old key in effect.
`Approve` in `internal/peerengine/record.go` overwrites the public key and `pinHubs` keeps each unchanged origin's port.
Nothing is dropped, so D8 parks nothing, and the forward word's recheck sees no port change.
An operator who replaces a key this way, without revoking first, leaves the old key's holder listening on the port the farm dials.

## Outside the incremental scope

These sit on text this round did not change, so they are not findings.
The first is serious enough to need the parent's or the writer's attention.

- **No root step is stated to install approved packages.**
  Today the Windows script installs `openssh-server`, git, tmux, `gate.farm.packages` and the toolchains' libraries (`farmSetupPackages` in `internal/gatecli/farmssh.go`).
  D9 takes hub packages out of that script, says nothing of packages in the peer setup script, and an approval rewrites no script and raises no revision.
  D3's reader returns no farm language or `gate.farm.toolchains`, so a .NET or Rust hub's libraries would not be listed.
  Package names would now reach a root script from a peer's offer, with no validation stated (today `IsDebianPackageName`).
  A first approval that brings a new package also needs a root step, against F15's "never for a new peer or a changed approval".
- **D11 can still move sshd off a port the operator used.**
  The drop-in's `Port` line replaces the default 22 whenever the recorded port differs: a WSL distribution defaulting to 2222, or `--ssh-port` anywhere.
  Today's WSL setup does the same with the port the operator types into `lym gate farm pair`.
- **A tagged Windows host of a WSL farm still answers discovery.**
  The logon task proxies the port whenever the host has `tailscale`, and the distribution cannot read the host's tags.
- **Recorded `tailscale` and `systemctl` boundaries have no contract test named**, which PATTERN-test-stand-ins asks of each recording.
  This machine's tailnet holds no tagged node and no other user's node, so those D12 cases have nothing to record here.
- **`wsl --shutdown` giving a new boot id is marked as not run.** The WSL refusal names it as a way to free ports.

## Focus verdicts

- D3 stand-ins: defect, F26.
- D8 revoked ports: a revoke and a narrowing approval are bounded by the boot rule; a replaced key is not, F27.
  The rule stays safe if sshd ends a forward early, so the unrun sshd behaviour is no defect.
- D8 and D9 stamps: no defect. The boot stamp and the new revision file cover earlier revokes and entries.
- D11 port: see the second bullet above.
- D4 to D7 test support: the split passes the scans; the job stand-in's home is in F26.
- D10 and D12 tool facts: no defect. The port proxy is marked unobserved with its sign and way forward, and the other facts name their source.
- D12 key retention: no defect. Expiry keeps the marked key, and only the 256-key bound removes it, as the Bound and the `tier0` criterion say.
- Added entries: Scope and Open risks agree with both; see the first bullet above for F15.
