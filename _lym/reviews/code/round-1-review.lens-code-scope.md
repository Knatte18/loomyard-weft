```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the board entry's goal points.

**Decisions.** There is no plan, and the record has no `Added after Discussion` entries; its other sections are empty. The goal points of the board entry under `## Goal` are:

- **G1:** an agent that checks its own work in a fresh worktree gets no check.
- **G2:** the agent runs a package nobody chose, because npx fetches a registry package of that name.
- **G3:** weigh three fixes: install at worktree creation, run gate.build before the first writer session, or give sessions an npm setting that stops npx from installing.

**Per change**

- **C1, the language table's `session` group** (`internal/langtable/langtable.go` with `Session`, `sessionFile` and `parseSession`; `internal/langtable/doc.go`; `TestParse_RefusesAMalformedTable` rows): traces to G3's third option, carrying the npm setting as a row fact. It builds G2.
- **C2, the typescript row's `npm_config_yes=false`** (`internal/langtable/languages.yaml:204-208`, `TestShipped_SessionSettingsOfEachRow`): traces to G2 through G3's third option.
- **C3, the pane env merges the row's settings** (`internal/hubgeom/hubgeom.go`: `sessionEnv`, `paneEnv`, `EnvEntries`): traces to G2, since this is how the setting reaches sessions. The change to `EnvEntries` is forced by C3: its contract is "what an agent in one sees", so it has to follow the pane env.
- **C4, comments describing the pane env** (`internal/reedengine/geometry.go:70-71`, `internal/envconfig/doc.go:13`, the `ReedGeometry` doc in `hubgeom.go:63-64`): forced by C3, because the comments would otherwise be stale.
- **C5, docs** (`docs/languages.md` section "The session group", `docs/typescript-hub.md:72-76`): forced by C1, C2 and C3. The line in `typescript-hub.md` saying a session type checks by running a gate call addresses G1 in prose.
- **C6, the research preamble and index entry** (`docs/research/typescript-hub-trial.md:7-10`, `docs/research/README.md:278`): forced by `PATTERN-research-preamble`, since the change acts on that study.
- **C7, integration test steps** (`internal/hubgeom/geometry_integration_test.go:290-308`): forced by C3, as test coverage of the changed behaviour.

**Per decision**

- **G1:** no code change builds it. The entry offers the three fixes in G3 as alternatives for the whole finding. The third, the one this diff chose, aims only at npx installing. So G1 is answered by documentation only (C5: a session type checks through a gate call), and the entry licenses that choice. This is not a scope finding.
- **G2:** built by C1, C2 and C3, backed by C4–C7.
- **G3:** the weighing is settled by picking the third option; C1, C2 and C3 build it.

**Findings**

None in this lens. Every change traces to G2 or G3 or is forced by a traced change. No goal point lacks a change that the entry's own "To weigh" framing would require.

Outside this lens: whether the setting closes G2 at all is code-correctness work, not scope. The handler's npx run showed that a package already in npx's cache, including the trial's `tsc`, still runs with `npm_config_yes=false`.

Tool calls: none. No throwaway repository was created.
