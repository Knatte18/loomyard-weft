```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the Goal points of the decision record.

**Decisions.** These are the Goal points. The record has no `Added after Discussion` entries.
- G1: bump tenter to v0.4.0 and copy its lym-agent test data into `grants.yaml`.
- G2: `read_only` autorun entries under `${worktree}` with `missing: forbid`, plus a test that `read_only` covers every `internal/autorunfiles` pattern.
- G3: grants on the sessions' own Go caches, with `GOCACHE`, `GOMODCACHE` and `GOPROXY` in `env.set`. lym creates both directories before every tented start, gate tier commands included.
- G4: `commondir` read-only with `missing: forbid`.
- G5: the `lym-state` grant replaced by per-entry read grants that leave out `lym-credentials`.
- G6: `${bolt}/_tenter` read-only.
- G7: a test that no grant reaches lym's credential directory.
- G8: no start guard for the autorun paths.

**Changes and what they trace to.**
- C1, the `go.mod`/`go.sum` bump to tenter v0.4.0: G1.
- C2, the autorun `read_only` entries `worktree-vscode-tasks`, `worktree-vscode-settings`, `worktree-envrc` and `worktree-idea` in `grants.yaml`: G2, and G1.
- C3, the `agent-go-build-cache`, `agent-go-module-cache` and `go-module-downloads` grants, the `env.set` `GOCACHE`/`GOMODCACHE`/`GOPROXY`, and the `env.keep` drop of GOCACHE and GOMODCACHE: G3, and G1.
- C4, `git-commondir` and `records-git-commondir` changed to `missing: forbid`: G4.
- C5, the `lym-state-*` per-entry grants: G5.
- C6, the `bolt-tenter` `read_only` entry: G6.
- C7, the other `grants.yaml` edits: G1. These are the `git_dir` placeholder comment, `type: file` on the `.git` entries, the `git-config`, `git-hooks`, `git-modules` and `git-worktrees` entries and their records twins, and the comment edits. With comments stripped, the file is identical to tenter v0.4.0's `cli/testdata/lym-agent/grants.yaml` (diff answered SAME), so these are part of the copy G1 asks for.
- C8, `createGoCaches`, its call in `forAgent` and the `home` seam threaded through `ForAgent`: G3's "lym creates both directories before every tented start". Every tented start reaches it through `shuttleengine.AgentConfinement` → `tenting.ForAgent`, and the code-run and gate path goes through `tentConfinement`. The one other direct `tenting.Confinement{...}` build, `internal/beamcli/dobbyprime.go:70`, fills only `ConfigDir` and starts nothing.
- C9, moving `readGrantsSections` into `grantssections.go` as a struct return with `envSet`: forced by C8, which needs `env.set` read. `internal/tenting/tenting.go` was 986 lines at the base, against the 1000-line cap in PATTERN-file-length; after the move it is 966.
- C10, the `TestForAgent` row `CreatesTheGoCachesTheEnvNames` and the `ForAgentUnder` `home` parameter in `export_test.go`: forced by C8.
- C11, `internal/autorunfiles/agentpolicy_test.go` and its `export_test.go`: G2's test.
- C12, `internal/tenting/agentpolicy_credential_test.go`: G7.
- C13, the `docs/overview.md` paragraph: forced, because it documents C2, C3, C5 and C8.

**Decisions and the changes that build them.**
- G1: C1 and C7, with C2–C6 inside the copy.
- G2: C2 and C11.
- G3: C3 and C8, with C9 and C10 forced.
- G4: C4.
- G5: C5.
- G6: C6.
- G7: C12.
- G8: built by omission. The diff adds no start guard: the shuttleengine guards are untouched and `tentcredentials` is unchanged.

**Findings:** none. Every change traces to a Goal point or is forced by one that does, and every Goal point is built. I created no throwaway repository.

Tool calls:
1. `wc -l internal/tenting/tenting.go` at the base and at HEAD, plus a grep for direct `tenting.Confinement{...}` builds. My context lacked the file's length, which decides whether the C9 move was forced, and any start path that skips `ForAgent`.
