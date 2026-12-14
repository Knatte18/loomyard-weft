```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each behaviour, signature, key or message the diff changes, find what reads, asserts or describes it, and report what is left wrong.

**Affected sets**

| Change | Set found | Covered? |
|---|---|---|
| `env["PATH"]` and `LYM_GIT_SHIM_DIR` in `tentConfinement` | `Line`/`Argv`, reed pane prelude, claude env file, codex engine, broker `spawnRunner`, operator `claudecli` launch, `tenter_test.go`, shuttleengine docs | **No** for the pane's own PATH (finding 1). Tests and docs are covered. |
| Shim refuses fetch, pull, push, `branch -D`, merge, stash and other ref writes | `contracts/orchrole`, `contracts/stencils`, plugins, docs | **No** (findings 2 and 3). The tag push in `role-beams.md:177` already failed in a tent, so it is unchanged. |
| `broker-git` verb, fifth request, after-accept message | `IsBrokerVerb`, creelengine docs, strandbroker docs, `PATTERN.md`, `pattern/PATTERN-strand-broker.md`, `docs/overview.md`, tests | Covered |
| `gitexec` spawns through `RealGit` | gitexec docs, `PATTERN-gitrepo-client-boundary`, spawn test | Covered |
| `git_shim_dir` placeholder and grant | agent policy, `go.mod` (tenter v0.5.0), operator launch, code runs, docs | Covered |
| `lym gitshim` verb and new packages | `main.go`, sandbox, stencil-seed and cwd allowlists, `PATTERN-cli-cobra`, `PATTERN-cwd-resolution`, `docs/overview.md` | Covered |
| `GitShimDirName` | lymdirs docs, `PATTERN-lym-files` | Covered |
| New `gitrepo` methods, `Stage` refactor, `ResetMoveOptions.ReadFloor`, `hostRunReason` constant | pinned-method list, gitrepo and fabric docs, existing callers (additive or same text) | Covered |
| Declared PATTERN changes (two) | `PATTERN.md` and `pattern/` | Both landed with the declared text |

**Findings**

1. **BLOCKING, design.** `internal/shuttleengine/tentaccount.go:229` (with `sessionPath`, lines 163-193): the session's PATH is **replaced**, not prefixed.
   - **What changes:** the value is the starting lym process's PATH plus the shim directory, set by `env 'PATH=…'` inside tenter. It overrides the pane shell's PATH, which the policy kept before (`agentpolicy/grants.yaml:420`, `keep: [PATH, …]`).
   - **Lost prepend:** reed's prelude puts lym's binary directory first (`internal/reedengine/panebin.go:39`), and that is discarded. Only the claude env file re-adds it, for the Bash tool alone (`claudeengine/command.go:358`). A codex session loses it altogether.
   - **Broker starts:** the runner inherits the creel daemon's environment (`internal/strandbroker/handlereffects.go:140`, `os.Environ()`). Such a session gets the daemon's PATH, on which a bare `claude` or `codex` is looked up (`claudeengine/config.go:24`, `codexengine/config.go:32`), along with `go`, `node` and the rest. A daemon started with a thinner PATH than the pane's breaks the launch or the session's tools.
   - **Against the record:** D1 asks for the shim directory to be put first on PATH, not for the pane's PATH to be swapped out. The fix is to prefix the shim directory onto the PATH the pane holds.

2. **MEDIUM, design.** `contracts/orchrole/role-beams.md:189-190`: the move note tells the new run to get the archived code with `git fetch origin refs/tags/archive/<slug>/…`.
   - A tented run in its worktree now gets this refused (`internal/gitshim/read.go:214`, `refuseAlways("fetch", wayRemote)`).
   - The stated way forward, "lym's run fetches, pulls and pushes", does not bring that tag.
   - The text was not updated with the refusal.

3. **MEDIUM, design.** `contracts/stencils/shed/shed-template-driver-guide.md:47`: the stranded-branch exception has the driver run `git -C <repo> branch -D <branch>` on a code repository.
   - For a tented driver, `<repo>` resolves to the code store, and the shim refuses the command (`internal/gitshim/read.go:751-812`, way forward "run it from a host shell").
   - The one raw-git repair the guide permits now always fails there, and the guide was not updated.

No throwaway repositories were created.

**Tool calls (5)**
1. Grep for PATH writers, the shuttleengine file list and env-var names in testkit: the manifest did not cover who else sets PATH or that a codex engine exists.
2. Grep of contracts, docs and stencils for git commands the shim now refuses, and for broker verb lists: these consumers were not in context.
3. `panebin.go`, codexengine PATH use, binary defaults and the policy's `keep` list: the pane-side PATH composition was not in context.
4. `role-beams.md` and the driver guide around the hits: needed to see who runs those commands.
5. Grep for the claude binary fallback and the broker runner's environment: one hop beyond the manifest.
