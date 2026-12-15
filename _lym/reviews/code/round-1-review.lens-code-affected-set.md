```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: I checked what outside the changed lines the tenter v0.6.0 → v0.7.0 bump in `go.mod` and `go.sum` forces.

**Each change and its affected set:**

1. **`go.mod` now requires tenter v0.7.0.**
   - **Docs and comments that name the required version:** `docs/overview.md:814`, `internal/tenting/tenting.go:20`, `pattern/PATTERN-tent-git-writes.md:110` and `internal/tenting/agentpolicy/grants.yaml:5` all say "the tenter version `go.mod` requires", with no version literal. No repository file outside `.lym`, `_lym/reviews` and `.scratch` names `v0.6.0`, `tenter@v0`, `approved/.lock` or `approved.lock`. Covered.
   - **The agent policy's parity test:** `internal/tenting/agentpolicy_test.go:29` reads `cli/testdata/lym-agent/grants.yaml` from the required module. That directory is identical at v0.6.0 and v0.7.0 (`diff -r` in the module cache). Covered, with no edit forced.
   - **The tenter API lym uses:** `CheckEnv`, `CheckKernel`, `CheckLegacyTIOCSTI`, `CheckNetwork`, `EnvPolicy`, `ExpandEnvSet`, `GrantPlaces`, `LandlockABI`, `MissingForbid`, `NewEventWriter`, `NewProxyServer`, `ParsePolicy`, `PlaceholderKindDir`, `Policy`, `ProxyConfig`, `ProxyNetwork`, `ProxyRoute`, `UntrustedModeEnforce`, plus `tentercli.Command`, `ExitError` and `ExitStatus`. The v0.6.0..v0.7.0 diff of `tenter/facade.go` adds `FileIdentity` and changes doc comments on `CheckApproval`, `Restrict`, `CheckApprovalStore`, `CheckProtectedFilesUnderReadOnlyPaths`, `ResolveReadOnlyPaths`, `ResolvePathGrants` and `ContractOf`. lym calls none of them directly. Covered, with no edit forced.
   - **The approval store's lock moving to `~/.local/state/tenter/approved.lock`** (`internal/grants/protected.go:29,40` at v0.7.0): no lym code or test names the old or the new path. lym's own `approval.lock` (`internal/lymdirs/dirs.go:306`) is a separate file. No grant in `agentpolicy/grants.yaml` reaches `~/.local/state/tenter`; its state grants are all under `~/.local/state/lym/…` (lines 235–263). The same holds for `hostgitpolicy/grants.yaml:85`, which grants read on `~/.local/state/lym`. Covered, with no edit forced.
   - **lym's second shipped policy, `internal/tenting/hostgitpolicy/grants.yaml`, is also subject to refusal points 1 and 3:**
     - Point 1: no grant reaches the tenter state directory.
     - Point 3: its write grants are `${worktree}`, `${git_dir}`, `${git_common_dir}/objects` and `${stage_dir}`. No other grant's path obviously passes through a link inside those.
     - `hostgit_test.go` (`TestForHostGit`, tier 0) parses the policy but starts no tented process. So this policy is covered by reading only, not by a test.
     - The record's Change names only the agent policy's parity and escape tests, so I raise no finding. I note it for the handler's scope view.
2. **`go.sum` swaps v0.6.0's sums for v0.7.0's.** Only `go.mod` reads it. `go mod download -json` returns the same `h1:kTupER7…` and `h1:0umSKy…` sums. Covered.
3. **The commit message.** It carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed: the change departs from no pattern, loosens no check and fixes no bug in lym. Covered.
4. **Declared PATTERN changes:** the directive declares none, and the diff touches no `PATTERN.md` or `pattern/` file. No `PATTERN-*` rule in the constraints applies to a dependency bump with no version literal elsewhere. Covered.
5. **Stencils:** none changed and none reference tenter's version or lock path. Not applicable.

**Findings:** none.

**Tool calls:**
1. A grep of the repository's docs, Go, YAML and templates for version literals and the old and new lock paths, because the manifest did not cover docs and fixtures.
2. A grep of `docs/`, `pattern/` and the tenting files for tenter version, approval store and state wording, to find prose that describes the changed behaviour.
3. A grep for the state directory and store path across `internal`, `cmd` and the policies, plus a list of files reading `grants.yaml`, to find a second policy file and any grant reaching tenter's state directory.
4. Reads of tenter v0.7.0's `ApprovalStorePath` and `ApprovalLockPath`, and of `hostgitpolicy/grants.yaml`'s grants, to judge both policies against refusal points 1 and 3.
5. A read of `approvalStoreBeneathHome` and of the test layout in `hostgit_test.go`, to settle the store's location and whether the hostgit policy is tested under a real start.

I created no throwaway repositories.
