---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/shuttleengine/codexengine/template.yaml:7
    summary: Codex's default writable_roots still names the host build cache ~/.cache/go-build, which the tent no longer grants, and not the agent caches GOCACHE and GOMODCACHE now name, so go in a tented Codex session under workspace-write cannot write its caches
    fix: "In internal/shuttleengine/codexengine/template.yaml, change the default `writable_roots: [~/.cache/go-build]` to `writable_roots: [~/.cache/lym-agent/go-build, ~/.cache/lym-agent/go-mod]`, the paths the shipped policy's env.set gives GOCACHE and GOMODCACHE. Update the expected default in internal/shuttleengine/codexengine/prepare_test.go:973 (`WritableRoots: []string{\"~/.cache/go-build\"}`) to the same list. Unverified: any other fixture or doc that quotes the old default; grep for `~/.cache/go-build` under internal/ and docs/ and update each hit that describes Codex's default."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/tenter-network.md:27
    summary: The page's env block, which operators merge into the shipped policy's env, still keeps GOCACHE and GOMODCACHE, which the shipped policy now sets; tenter refuses a name an env section both keeps and sets, so following the page yields a policy no start accepts
    fix: "In docs/tenter-network.md, in the yaml block's `env.keep` list, delete `GOCACHE, GOMODCACHE, ` so the line reads `GOPATH, GOFLAGS, GOTOOLCHAIN, TMPDIR]`, matching internal/tenting/agentpolicy/grants.yaml's env.keep."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: internal/autorunfiles/agentpolicy_test.go:1
    summary: The test's file header and name, and the overview sentence, claim every autorun file stays read-only, but autorunfiles patterns match at any depth of a repository while the policy entries and the test cover only the worktree root
    fix: "Narrow the wording to the root. In internal/autorunfiles/agentpolicy_test.go, change the file header to `// agentpolicy_test.go checks that lym's agent policy keeps each autorun file at a task worktree's root read-only.` and rename `TestAgentPolicy_KeepsEveryAutorunFileReadOnly` to `TestAgentPolicy_KeepsEachAutorunFileAtTheWorktreeRootReadOnly`, its doc comment opening with the new name. In docs/overview.md:797, change `The shipped policy keeps the worktree's editor and direnv files that run on open, as \"internal/autorunfiles\" lists them, read-only,` to say it keeps them read-only at the worktree's root, such as `The shipped policy keeps the editor and direnv files at the worktree's root that run on open, as internal/autorunfiles lists them, read-only,` (keep the backticks around the package path)."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/tenting/agentpolicy_credential_test.go#TestAgentPolicy_GrantsNoPathToTheCredentialDirectory
    summary: The credential test misses grant forms that reach the directory (an absolute home path, a trailing slash, a pattern beneath it such as ~/.local/state/lym/*/slack.json), while its doc comment claims it pins that no grant reaches it
    fix: "In the test, before matching, clean each grant path with path.Clean (drops a trailing slash). Treat a grant reaching the directory from beneath when the grant's path has more elements than the credential path and path.Match of the grant's leading elements, cut to the credential path's element count, matches the credential path; this replaces the strings.HasPrefix check. Leave absolute and placeholder paths out, and say so in the doc comment: change its third and fourth lines to state that it judges grants written under `~/`, and that a grant matches when its path, any element of which may be a pattern, names the directory, one above it, or one beneath it. A fix that widens the check names as unverified that the test still fails once a grant reaching the directory is added."
  - id: F5
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:428
    summary: The package line for internal/tenting/ lists its responsibilities but not the new creation of the Go caches the policy's env names, which the package doc now states
    fix: "In docs/overview.md:428, append to the internal/tenting/ line's list, before `and rendering the shell line`, the item `creating the Go caches the policy's env names,`."
---

### [MEDIUM] Codex's default writable root still names the host build cache

**Location:** `internal/shuttleengine/codexengine/template.yaml:7`

**Issue:** A Codex session starts through the same tented path as a Claude session.
The shipped policy now hands go `GOCACHE=~/.cache/lym-agent/go-build` and `GOMODCACHE=~/.cache/lym-agent/go-mod`, and no longer grants `~/.cache/go-build`.
Codex's `workspace-write` sandbox still lists only `~/.cache/go-build` as writable outside the workspace, so go inside that sandbox cannot write either cache env.set names.
I read the template default and its `prepare_test.go:973` fixture.

### [MEDIUM] tenter-network.md's env block keeps names the shipped policy now sets

**Location:** `docs/tenter-network.md:27`

**Issue:** The page tells the operator to merge its `env` entries into the shipped policy.
Its `keep` list still holds `GOCACHE` and `GOMODCACHE`, which the shipped `grants.yaml` now sets in `env.set`.
tenter v0.4.0's `CheckEnv` refuses a name the section both keeps and sets (`tenter/facade.go:433`).

### [LOW] Autorun test and overview claim more coverage than the root entries give

**Location:** `internal/autorunfiles/agentpolicy_test.go:1`

**Issue:** `autorunfiles.patterns` match at any depth of a repository (`autorunfiles.go`), so `sub/.envrc` is an autorun file that Finalize halts on.
The policy and the test cover only `${worktree}/<pattern>`, which is what the decision record asks for.
The test name, its file header and the overview sentence read as if every autorun file were read-only.

### [LOW] Credential test misses grant forms that reach the directory

**Location:** `internal/tenting/agentpolicy_credential_test.go#TestAgentPolicy_GrantsNoPathToTheCredentialDirectory`

**Issue:** The test checks beneath-paths with a literal `strings.HasPrefix` and ancestors with `path.Match` in `~` form only.
A grant such as `~/.local/state/lym/*/slack.json`, `~/.local/state/lym/` or `/home/u/.local/state/lym` passes it, and each would make lym's launch guard refuse every start.
The shipped policy passes the test correctly; the gap is in what the doc comment claims.

### [NIT] Overview package line omits the cache creation

**Location:** `docs/overview.md:428`

**Issue:** The `internal/tenting/` line in the package tree does not list the new creation of the Go caches that the package doc now states.

## Rejected

None of the lens findings were rejected.

## Focus notes

- Cache creation on every start path: every tented start reaches `tenting.ForAgent` through `shuttleengine.AgentConfinement`, including gate tier commands, drift steps and card verifies (via `CodeRunConfinement` → `tentConfinement`).
  The edges hold: a relative value is skipped, a nested start finds the caches already made, and an oddly typed env section is refused by lym's parse as tenter refused it before.
- Tenter expands `~/` with `os.UserHomeDir` in `prepareStart`, the same source `ForAgent` passes, so lym creates the paths go receives.
- `buildcache.Trim` trims only the host's cache.
  The agent caches are not trimmed, but the record does not ask for that, so I raised no finding.
- The grants file matches tenter v0.4.0's test data once comments are stripped, so the choice of per-entry `lym-state-*` grants is tenter's.
  I found no lym code a tented session needs under the state directory that those grants leave out, but I did not trace every state-dir reader.
