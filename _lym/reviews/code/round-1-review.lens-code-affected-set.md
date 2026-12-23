```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. What the diff's changes force outside the lines it touches.

**List: change, set found, covered or not**

1. **Focus text (`orch-template-compact.md`)**
   - Callers: `RenderCompactFocus`, used by `startCompacting` and `tickCompacting`. It is only reached after the handoff gate passes, so "the handoff you just wrote" holds. Covered.
   - Tests: `prompt_test.go` pins one line only, and `watcher_test.go` `compactFocus` renders the text live. Neither pins the wording. Covered.
   - Paths that re-read after a compact: `reloadAfterCompaction` and the `PhaseCompacting` branch of `ResumeContext` both name the role and `LastHandoff`. Covered.
2. **Handoff template: heading and fork slug**
   - Renderer and registration: `RenderNoteTemplateFile` and the registry entry are unchanged.
   - Tests: `contracts/stencils/govalues_test.go:67` needs the output-paths command, which is still in the text. No test or fixture pins `# Orch note`. Covered.
   - Reader of the slug: `role-stop-forks.md` matches. Covered.
3. **Rename in the request, soft-request, refusal and resume stencils**
   - Tests assert paths, not wording. The role and both skills match. Covered.
4. **Rename in command help and docs**
   - `distill`, `refresh`, the `orch` group help, `status`, `watch`, `cleanup` and `docs/overview.md` all say handoff. Covered.
   - `lym beam start` help: **not covered** (finding 1).
   - `internal/orchengine/doc.go` cycle-mode section: **partly covered** (finding 2).
5. **Resume stencil header, "or compact"**: matches `watcher_compact.go` and `resumecontext.go`. An auto-compaction uses the reload stencil, whose header already says so. Covered.
6. **Glossary entry**
   - `lym heddle glossary` prints the file, and its test compares with `heddleengine.Glossary()`, so nothing is pinned. The `move note` line rules out "handoff" for that other thing, which is consistent. Covered.
7. **`cycle_mode` comment**: matches `tickHandoff`, `startCompacting` and `startClearing`. The key, value and category are unchanged, and I found no test or doc quoting the old comment. Covered.
8. **Rule documents**: no PATTERN entry or background I hold describes the changed wording. No PATTERN changes are declared, and the commit carries no `Pattern-Departure:` trailer and needs none. Covered.

**Findings**

1. **MEDIUM, class `consistency`**, `internal/beamcli/cli.go:371`
   - Summary: the operator-facing help of `lym beam start` still says the orch "starts from the last handoff note", while the diff renames the same file in the sibling help of `lym orch distill` and `refresh`. The answer key asks for "handoff" in every text lym ships.
   - Evidence: `internal/beamcli/cli.go:371`; the same fact is already renamed at `internal/orchcli/doc.go:31`.
   - Fix: write "else starts from the last handoff, else".

2. **NIT, class `consistency`**, `internal/orchengine/doc.go:78`
   - Summary: the edited sentence uses two words for one thing: "Both modes write the handoff first, and neither clears or compacts before the note gate has passed." The cycle section of the same package doc also still says "note request" for what the stencil headers now call the handoff request.
   - Evidence: `internal/orchengine/doc.go:78`, `:167-174`; `contracts/stencils/orch/orch-template-handoff.md:1`.
   - The change description says the watcher's internal comments keep "note", so only the mixed edited sentence needs a fix, such as "before the handoff is written".

**Tool calls (2)**
- Repository-wide search for leftover wording, template names, fixtures, job-text rows and glossary readers: my context lacked `govalues_test.go`, the `jobtexts_test.go` rows and a check of `shipped.json` and the autonomy texts.
- Help text of the `orch` group, `status` and `watch`, plus a search of the docs and `beamcli` for "handoff": my context held only single grep lines of these.

I created no throwaway repository and ran no tests.
