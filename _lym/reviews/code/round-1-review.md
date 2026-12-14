---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: internal/tenting/agentpolicy/grants.yaml#git-refs
    summary: D8 and the ruling to merge main and bump tenter are not built, so the shipped policy still writes the code store and every tented start in a linked worktree is refused with a way forward that cannot clear it
    fix: "Carry out the record's added entry: T2 is on main as 1a67c514d (go.mod tenter v0.5.1), so merge main into this branch, then bump go.mod and go.sum to github.com/Knatte18/tenter v0.6.0. In internal/tenting/agentpolicy/grants.yaml remove the git-objects, git-refs and git-logs grants; rewrite the header's first reachable-item bullet so it names only the records store's (Bolt's common dir's) refs and objects and states the code store read-only inside a tent; rewrite the comment above git-common-dir to say a linked worktree's session writes only its own admin dir, the code store's objects, refs and logs being read-only, and that in a main checkout the git-dir grant covers the common dir. TestAgentPolicy_MatchesTenterLymAgentTestData in internal/tenting/agentpolicy_test.go must then pass against v0.6.0's cli/testdata/lym-agent/grants.yaml. Add the acceptance criteria's two tier-1 tests: a test of the shipped policy that parses agentpolicy/grants.yaml and asserts no grant with write access has a path at or under ${git_common_dir}/objects, ${git_common_dir}/refs or ${git_common_dir}/logs, and that git-shim-dir's access is exactly [read, exec]; and a tenter-driven test that starts a tented process under the shipped policy in a linked worktree, runs the real git by its full path to update a ref of the code store and asserts it fails, then writes the worktree's own index and asserts it succeeds. Unverified: that v0.6.0 is reachable from this machine's module proxy; if it is not, the run stays held as the ruling says."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-tent-git-writes.md:115
    summary: The grants rule cites only TestAgentPolicy_MatchesTenterLymAgentTestData as holding it, a parity test that never checks the absence of a write grant on the code store
    fix: "In pattern/PATTERN-tent-git-writes.md, section The grants, change the Held by line to name the tier-1 shipped-policy test F1 adds (by its name and file, internal/tenting/agentpolicy_test.go) beside TestAgentPolicy_MatchesTenterLymAgentTestData, and the tenter-driven ref-write test F1 adds, by its name and file."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/tenter.go#checkStart
    summary: The prime refusal sits after tenter's check start, so a prime start that tenter refuses or cannot start gets the approval or runnable-binary way forward, which clears nothing there
    fix: "In checkStart, when guard.primeGitDir is not empty and check returns an error (ErrRefused or any other), return an error that keeps the tenter error wrapped and adds the prime refusal's text: the git dir guard.primeGitDir is the code store's common dir, and the way forward is the prime's work from a host shell or keyName(TentingKey) off, ahead of the approval line. The not-enforced exception needs tenter's own report, so the refusal cannot move ahead of the check start while that exception stands; keep the existing refusal after a passing check as it is. Add a TestTentReach row whose fake check returns errors.Join(tenting.ErrRefused, errors.New(\"tenter: config directory not approved\")) for a launch in the prime, asserting the error names the common dir, the host shell and shuttle.tenting off."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-correctness
    location: internal/shuttleengine/tenter.go#checkStart
    summary: Without landlock the lift of the shim root and host git root never takes effect, since userStateDir, probed whole and holding both, is reported writable with them and refuses through the generic message
    fix: "The parent chooses one. (a) Accept: on a host without Landlock every guarded path is writable, userStateDir included, so the start stays refused by the generic message whatever D9 lifts; the board note tenting-na-without-landlock covers making such a host run untented, and the TestTentReach row ALaunchThatCanWriteTheCodeStoresRefsWithoutLandlockStarts should then say in its comment that it pins only the lift, not a start a real host makes. (b) Build it here: in checkStart, while !enforced, return the report with no write refusal at all, so no guarded path refuses a start on a host without Landlock, and change TestTentReach's no-landlock rows to report userStateDir writable too; this widens D9, which exempts only its own probes."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/tenting/tenting.go#OutdatedAgentPolicyWayForward
    summary: With an empty ConfigDir, a start outside a hub, the way forward tells the operator to copy the policy to the hub's _tenter/grants.yaml, a hub such a start has none of
    fix: "In OutdatedAgentPolicyWayForward, when c.ConfigDir is empty, leave out the words naming the hub's _tenter/grants.yaml and name only c.GrantsFile() as the copy's target, followed by the approval line."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/tenterreach.go#tentGuards
    summary: A start whose worktree root holds no .git of its own, such as a standalone run on a subdirectory of a checkout, gets neither the code-store probes nor the prime refusal
    fix: "Unverified: whether a tented standalone start ever takes a subdirectory of a checkout as its worktree root; NewDetachedRunner allows it. If it does, in tentGuards resolve the checkout that holds worktreeRoot (its nearest ancestor with a .git entry) for the git-writes and prime branch instead of dotgit.Read(worktreeRoot) alone, and add a TestTentReach row for a launch from a subdirectory of a linked worktree that can write the code store's refs."
---

The diff builds D9's probes and prime refusal and the two PATTERN documents, and the declared PATTERN entries land with their declared text.
It does not build D8: the shipped agent policy still grants the code store's `objects`, `refs` and `logs`, and `go.mod` still requires tenter v0.5.0.
D11's note exists on the board (`tent-records-git-via-broker`, project `closed-area`), naming the `bolt-git-objects`, `bolt-git-refs` and `bolt-git-logs` grants.

### [BLOCKING] D8 and the merge-and-bump ruling are not built

**Location:** `internal/tenting/agentpolicy/grants.yaml`, `go.mod`

**Issue:** `git diff --stat 9f75b6735..HEAD` touches neither file.
`grants.yaml` keeps `git-objects`, `git-refs` and `git-logs` at `[read, write]`, and its header still lists "every ref and object of both git common dirs" as reachable.
`go.mod` requires tenter v0.5.0, while `main` already holds T2 (`1a67c514d`, v0.5.1), which the record's added entry says this run waits for, merges and then bumps to v0.6.0 on top of.
Both tier-1 tests the acceptance criteria name are absent.
With D9 built and D8 not, every tented launch, revival and code run in a linked worktree on a landlock host is refused.
The refusal says the shipped policy "grants no such write" and tells the operator to copy it, which still holds the grants, so following it never clears the refusal.
The same false statement stands in `PATTERN-tent-git-writes` (its lead and The grants), `PATTERN-strand-broker`'s new lead clause and `internal/shuttleengine/doc.go`; all become true once D8 lands, so they get no finding of their own.

### [MEDIUM] The grants rule cites a test that does not hold it

**Location:** `pattern/PATTERN-tent-git-writes.md:115`

**Issue:** `TestAgentPolicy_MatchesTenterLymAgentTestData` compares the policy with tenter's copy, so it passes whether or not the copy grants the writes.
The rule's `(test)` mark needs a test that fails when a write grant on the code store returns.

### [MEDIUM] The prime refusal comes after tenter's check start

**Location:** `internal/shuttleengine/tenter.go#checkStart`

**Issue:** `checkStart` runs `check`, returns `refusedStart` on `ErrRefused` and the runnable-binary error on any other failure, and only then tests `guard.primeGitDir`.
`tentConfinement` has also created the hub directories by then.
In the prime, a config not approved yields "approve it with `lym tenter approve`"; the operator approves, starts again and only then meets the prime refusal.
D9 asks for the prime refusal on any layers, naming the host shell or the switch off.
Under the namespaces layer tenter does not refuse a prime on its own: the policy's `git-commondir` entry is `missing: forbid`, not `missing: refuse` as the record states, and `worktree-git-file`'s `type: file` skips a directory `.git` without a line (tenter v0.5.0, `internal/grants/readonly.go`).
So on a host whose policy is approved, a prime launch or revival reaches the new refusal.

### [MEDIUM] Without landlock, the lift of the two roots never takes effect

**Location:** `internal/shuttleengine/tenter.go#checkStart`

**Issue:** The shim root and the host git root lie under `userStateDir`, which `tentGuards` probes too.
`Confinement.Check` counts a directory writable when anything beneath it is.
`checkStart` lifts only the exact `gitWrites` paths, so `userStateDir` stays and the generic "list under read_only" refusal fires.
On a host without Landlock every guarded path is writable anyway, so no start goes on there, as before this change.
The `TestTentReach` no-landlock row fakes a report holding the refs path alone, a report no real host gives.
Making such a host start untented is the board note `tenting-na-without-landlock`'s, so the choice goes to the parent.

### [LOW] The outdated-policy way forward names a hub a start outside one lacks

**Location:** `internal/tenting/tenting.go#OutdatedAgentPolicyWayForward`

**Issue:** `forAgent` leaves `ConfigDir` empty when there is no Bolt, and `GrantsFile` then names "the grants.yaml tenter finds from the start's worktree", while the text before it still says "the hub's _tenter/grants.yaml".
Code-run confinements and `git_check` config directories reach the same text; with a hub's `ConfigDir` set it is right for both, since both read the hub's `_tenter/`.

### [LOW] A worktree root below its checkout escapes the git probes

**Location:** `internal/shuttleengine/tenterreach.go#tentGuards`

**Issue:** `dotgit.Read` reads only `<worktreeRoot>/.git`, so a root that is a subdirectory of a checkout adds no git path, no git write and no prime.
Hub launches, revivals and code runs pass `WorktreePath()`, the checkout root, so the gap reaches only a detached runner.

## Rejected

- A start in Bolt probing the records store's `objects`, `refs` and `logs` as code-store writes: `forAgent` refuses a start with no records worktree under the shipped policy's `records` placeholder before any probe, and no runner I read takes Bolt as its worktree root.
- The `logs` directory missing at a start: the probe judges the nearest existing directory, the common dir, which no grant writes, so a missing `logs` is not reported.
- The merge danger's `two-way` call and the blast radius `shuttle`: the diff changes no record format, config meaning or outward push, and launches, revivals and code runs all lie in `shuttleengine`.
- The code-scope lens's separate MEDIUM for the unmerged ruling: it is the same defect and the same fix as F1, so it is folded into F1.
