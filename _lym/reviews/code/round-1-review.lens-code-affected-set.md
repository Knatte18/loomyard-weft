```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches. I found two members it leaves wrong and one minor gap.

**Per change: the affected set I found, and whether the diff covers it**

1. **`forAgent` / `ForAgentUnder` signature (new `home` seam).**
   - `ForAgent` at `tenting.go:411` passes `os.UserHomeDir`: covered.
   - `export_test.go` `ForAgentUnder`: covered.
   - `TestForAgent`, which calls it at `tenting_test.go:409`: covered.
   - `AgentConfinement` (`shuttleengine/tenter.go:89`) reaches it through `ForAgent`, and its error doc already says "a directory cannot be created": covered.
2. **`readGrantsSections` moved into `grantssections.go`, now returning a struct.** Its only caller is `forAgent`: covered.
3. **New behaviour: create the Go caches.**
   - Every tented start goes through `ForAgent`: `AgentConfinement`, `tentConfinement`, `CodeRunConfinement`, and from them the `Confine` users in driftengine, cardverify, gatecli and gaterun: covered.
   - The `ForAgent` and package docs in `tenting.go`, and `docs/overview.md:794`: covered.
   - The package line in `docs/overview.md:428` doesn't mention the new responsibility: not covered (NIT).
4. **`env.keep` drops `GOCACHE`/`GOMODCACHE`; `env.set` now fixes `GOCACHE`, `GOMODCACHE` and `GOPROXY`.**
   - `docs/tenter-network.md:24-27`, whose block operators merge into the shipped policy's `env`, still keeps both: **not covered**.
   - The Codex engine's default `codex.writable_roots` is still `~/.cache/go-build` (`codexengine/template.yaml:7`): **not covered**.
   - `farmserve/golang.go` and `farmlisten/dependencies.go` set their own `GOCACHE`/`GOMODCACHE` outside any tent: not affected.
   - `buildcache` trims the host's cache only: not affected; I raise nothing there.
5. **Grant renames (`go-build-cache` → `agent-go-build-cache`, `lym-state` → per-entry `lym-state-*`).** No Go code, doc, stencil or fixture names the old grant names, beyond the parity test with tenter's data: covered.
6. **New `read_only` entries (autorun files, `commondir` now `forbid`, git config/hooks/modules/worktrees, `${bolt}/_tenter`).** Readers are tenter and the two new tests, plus `docs/overview.md`: covered.
7. **`autorunfiles` `export_test.go` exposing `Patterns`.** Only the new test uses it: covered.
8. **Repository rules.**
   - PATTERN-lym-files and PATTERN-code-conventions: the cache paths live only in the policy, and `policyStateDir` is a named constant.
   - PATTERN-file-length: `tenting.go` is 966 lines, under the 1000 cap.
   - PATTERN-engine-parity: see finding 2.
   - The directive declares no PATTERN changes, and no commit carries a `Pattern-Departure:` trailer.
   - No stencil changed.

**Findings**

1. **MEDIUM · consistency · `docs/tenter-network.md:24-27`**
   - **Summary:** this page tells the operator to merge its block's `env` entries into the shipped policy's `env`, and its `keep` list still holds `GOCACHE` and `GOMODCACHE`. The shipped policy now sets both in `env.set`. tenter's `CheckEnv` refuses a name the section both keeps and sets, so following the page yields a policy tenter refuses, and no tented start runs.
   - **Evidence:** `docs/tenter-network.md:27`; the shipped `grants.yaml` `env.set` (diff 004, lines 232-233); `tenter@v0.4.0/tenter/facade.go:433`.
   - **Fix:** drop `GOCACHE, GOMODCACHE` from the page's `keep` list.
2. **MEDIUM · design · `internal/shuttleengine/codexengine/template.yaml:7`**
   - **Summary:** Codex sessions start through the same engine-neutral tented path (`checkSessionStart` / `checkTenterStart` take any `Engine`, `shuttleengine/tenter.go`). The policy now sets `GOCACHE=~/.cache/lym-agent/go-build` and no longer grants `~/.cache/go-build`. But the Codex sandbox's default writable root is still `~/.cache/go-build`.
   - **Consequence:** in `workspace-write` mode, go inside a tented Codex session can't write the build cache `GOCACHE` names. The writable root it is given is one the tent no longer grants.
   - **Evidence:** `template.yaml:7`; `shuttleengine/tenter.go` (`checkSessionStart`); grants diff 004, lines 45-55 and 232.
   - **Fix:** point the default at `~/.cache/lym-agent/go-build`, along with the `prepare_test.go:973` fixture, and add the module cache if Codex sessions download modules.
3. **NIT · consistency · `docs/overview.md:428`**
   - **Summary:** the package line for `internal/tenting/` lists its responsibilities but not the new creation of the Go caches, which the package doc now names.
   - **Evidence:** `docs/overview.md:428`; `tenting.go` package doc (diff 005, line 188).

**Tool calls**
1. Grep across Go, md, yaml and tmpl for the old grant names, `GOCACHE`/`GOMODCACHE` and the host cache paths, plus the `tenting.go` length and package listing: the manifest held no readers of the changed keys outside tenting.
2. Read `docs/tenter-network.md` and the Codex `template.yaml` writable roots: the first grep surfaced them, and the manifest lacked them.
3. Grep codexengine for tenting, and docs/pattern for Go cache mentions: to confirm whether Codex sessions are tented.
4. Grep `checkSessionStart` for engine restrictions: to confirm the tented start is engine-neutral.
5. Grep `docs/overview.md` for the package lines of tenting and autorunfiles: to check the package listing.

I created no throwaway repositories.
