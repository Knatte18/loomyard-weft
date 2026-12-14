```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the decision that asks for it (code-scope lens).

**Changes and the decision each traces to**

- **C1.** `tentGuards` probes the code store's `objects`, `refs` and `logs`, the git shim root and the host git policies' root as `gitWrites`, and marks a prime as `primeGitDir` (`internal/shuttleengine/tenterreach.go:29-35`, `:92-103`, `:127-143`). Traces to D9 (start check probes).
- **C2.** `checkStart` refuses the prime, has a separate refusal for git writes naming the outdated policy, and lifts both where landlock is missing. `codeRunConfinement` clears `primeGitDir` (`internal/shuttleengine/tenter.go:156-157`, `:197-217`). Traces to D9 (prime refusal, way forward, not-enforced carve-out).
- **C3.** `Confinement.OutdatedAgentPolicyWayForward`, `agentPolicyFile`, `Check.LandlockMissing` and `layerLandlock` (`internal/tenting/tenting.go:700-717`). Forced by C2.
- **C4.** `HostGitConfigRoot`, with `HostGitConfigDir` rebuilt on it (`internal/tenting/hostgit.go:49-71`). Forced by C1, which probes the host git policies' root.
- **C5.** Comment updates to the `doc.go` start-check paragraph, the `tenter.go` file header and the `checkStart` and `tentGuards` doc comments. Forced by C1 and C2.
- **C6.** `TestTentReach` gains rows for the probes, the prime and the not-enforced case, plus `primeCheckout` (`internal/shuttleengine/tenterreach_test.go`). Traces to D9's tier-0 acceptance tests.
- **C7.** `tenter_test.go` moves to `linkedCheckout`, and `tentVars` and `codeRunVars` take the code store. Forced by C2: a prime fixture would now be refused (commit `05f7685ef`).
- **C8.** `PATTERN.md` gains the new `PATTERN-tent-git-writes` line and the changed `PATTERN-strand-broker` line. `pattern/PATTERN-tent-git-writes.md` is new, and `pattern/PATTERN-strand-broker.md` gains a git request section. Traces to the Goal's Delivers point: `PATTERN-tent-git-writes` (new) and the git request section of `PATTERN-strand-broker`.

No change lacks a trace.

**Decisions (Goal points and the Added-after-Discussion entry) and the changes that build them**

- **D8** (Delivers: `grants.yaml` drops `git-objects`, `git-refs` and `git-logs`; the header and git grants' comment are rewritten; `go.mod` is bumped to the matching tenter version): no change builds it.
- **D9** (Delivers: the `tentGuards` probes and a tented prime launch or revival refused before tenter starts): built by C1, C2, C3, C4 and C6. C5 and C7 are forced.
- **D11** (Delivers: the `closed-area` board note): no diff change. Board note F1, `tent-records-git-via-broker`, exists in project `closed-area` and names the `bolt-git-objects`, `bolt-git-refs` and `bolt-git-logs` grants. It is satisfied outside the diff.
- **PATTERN docs** (Delivers): built by C8.
- **Exports, the `git_shim_dir` placeholder:** already in `grants.yaml` at HEAD, from an earlier part. Nothing is owed.
- **Exports, the prime refusal (caller: tented launch and revival):** built by C2.
- **Added after Discussion (parent, 2026-12-14), wait for T2, then merge main and bump `go.mod` v0.5.1 → v0.6.0:** no change builds it. `main` holds T2's tenter v0.5.1 (`1a67c514d`). The branch's base is `9f75b6735`, it has no merge of `main`, and its `go.mod` still requires v0.5.0.

**Findings**

1. **BLOCKING, scope.** Location: `internal/tenting/agentpolicy/grants.yaml`, `go.mod`.
   - Summary: D8 is not built. The shipped policy still grants `git-objects`, `git-refs` and `git-logs` `[read, write]`, and its header still lists "every ref and object of both git common dirs" as reachable. `go.mod` stays at tenter v0.5.0 instead of the v0.6.0 bump. The tier-1 shipped-policy test and the tier-1 tenter-driven ref-write test that the acceptance criteria name are absent as well.
   - Combined with D9 as built (C1/C2), every tented start in a linked worktree under the policy this branch ships is refused. Following the refusal's way forward, copying the shipped policy, does not clear it. `_lym/landing/summary.md`'s Design decisions bullet says the same.
   - Evidence: `internal/tenting/agentpolicy/grants.yaml` grants `git-objects`, `git-refs` and `git-logs` `[read, write]`, and its header bullet says "every ref and object of both git common dirs". `go.mod:8` reads `github.com/Knatte18/tenter v0.5.0`. `git diff --stat 9f75b6735..HEAD` lists neither file.
   - Fix: once T2 has landed (it is on `main` as `1a67c514d`), merge `main`, bump `go.mod` to tenter v0.6.0, and make D8's `grants.yaml` changes (drop the three grants, rewrite the header and the git grants' comment). Add the tier-1 shipped-policy test and the tenter-driven ref-write test. If v0.6.0 is not yet reachable, defer to the parent: the ruling holds this run until then.
2. **MEDIUM, scope.** Location: the branch's merge state against `main`.
   - Summary: the Added-after-Discussion ruling ("once T2 lands it merges main and bumps go.mod v0.5.1 -&gt; v0.6.0 on top") is not carried out. T2 has landed on `main` (`1a67c514d`, tenter v0.5.1), but the branch has no merge of `main`.
   - Evidence: the review range's `git log` shows three commits and no merge. `git show main:go.mod` reads v0.5.1, against the branch's v0.5.0.
   - This is the same fix as finding 1; it is reported apart because the ruling is a separate decision point.

No tool calls; no throwaway repositories created.
