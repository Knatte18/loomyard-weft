```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each thing the diff changes, I found what reads, asserts or describes it and checked whether the diff leaves any of it wrong.

**Affected set, per change**

1. **New constant `shuttleengine.SubagentShellDirectoryRule`** (`internal/shuttleengine/subagentbrief.go:8`).
   - Users: `claudeengine/subagents.go:89` and `codexengine/subagents.go:37`. Covered.
   - Seam scan: `seam_enforcement_test.go:31-33` only governs imports of concrete engines. Engines importing the root `shuttleengine` package is common already (`accountadmit.go`, `audit.go` and others). Covered.
   - Same rule already exists elsewhere: `heddleengine/shipped.json:21`, `lym-shell-directory`, rendered into `CLAUDE.local.md`/`AGENTS.override.md`. **Not covered**, see F1.
2. **Claude passage now includes the no-cd sentence** (`subagentEffortText`).
   - Caller `claudeengine.go:381` and manifest item `SubagentPassageKey` at `claudeengine/manifest.go:264`. Items are matched by key, so parity holds. Covered.
   - Test `subagents_test.go`: the WithSkills and WithoutSkills rows assert the sentence. Covered.
   - `testdata/settings-golden.json` is the settings document, not the prompt, so it needs no change. Covered.
   - `claudeengine/doc.go:497` was updated. Covered.
   - `docs/overview.md:845` still lists only effort and skills. **Not covered**, see F2.
   - Stencils that say what the brief must carry: `contracts/stencils/engine/claude/darn-subagents.md:8` and `assist-fan.md:7`. **Not covered**, see F3.
3. **Codex passage now includes the no-cd sentence** (`subagentPassage`).
   - Caller `codexengine.go:208` and manifest item at `codexengine/manifest.go:231`. Covered.
   - `prepare_test.go:1209` asserts it. Covered.
   - `codexengine.go:150` describes when the passage appears, not what it holds. Covered.
   - `docs/overview.md:871` says only which effort the passage carries. Covered.
   - Stencil `contracts/stencils/engine/codex/darn-subagents.md:8`. **Not covered**, see F3.
4. **File headers and doc comments** in both `subagents.go` files were updated. Covered.
5. **PATTERN declarations:** the directive declares none. Nothing to land.
6. **Commit message** (cc380ea65): no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed apart from the one F1 would need. Covered.

**Findings**

- **F1 — BLOCKING, design**
  - Location: `internal/shuttleengine/subagentbrief.go:8`
  - Summary: the diff copies the text of the shipped heddle rule `lym-shell-directory` into a second store, a Go constant. This breaks PATTERN-heddle-instructions, "Placing an instruction". `placement-rules.md` §3 says "When no carrier reaches exactly those agents, fix the loading; never copy the text."
  - Evidence: `heddleengine/shipped.json:21` holds "Never \`cd\`: reach another directory through an absolute path, \`git -C &lt;dir&gt;\` or \`env -C &lt;dir&gt;\`." The new constant repeats the same rule and the same alternatives. No `Pattern-Departure:` trailer explains this.
  - Fix: build the brief sentence from the shipped entry's text through `heddleengine`, which the engines already import (`claudeengine/manifest.go`, `codexengine/manifest.go`), so the rule is stored once. Otherwise add a departure trailer.

- **F2 — LOW, consistency**
  - Location: `docs/overview.md:845`
  - Summary: the overview still says the appended prompt names the effort and "the skills a subagent's brief names". It now leaves out the no-cd brief that the diff adds to the same passage.
  - Evidence: `docs/overview.md:845-846`, compared with `claudeengine/doc.go:497`, which the diff updated.

- **F3 — LOW, consistency**
  - Location: `contracts/stencils/engine/claude/darn-subagents.md:8`, `contracts/stencils/engine/codex/darn-subagents.md:8` and `contracts/stencils/engine/claude/assist-fan.md:7`
  - Summary: the role stencils list what to take from the subagent passage: the effort for each call and the skills for each prompt. They do not mention the new no-cd brief. The slip happened in a Darn-Write row, so a writer following its stencil's list may leave the sentence out of the brief.
  - Evidence: `darn-subagents.md:8` reads "Give each Agent call the \`effort\`, and each prompt the skills, that the subagent passage of your system prompt names."

I created no throwaway repositories.

**Tool calls**
1. grep over `internal`, `cmd`, `pattern`, `docs` and `contracts` for every reader and description of the subagent passage. The manifest covered only the two engines' own files.
2. Read the relevant lines of `docs/overview.md`, the `darn-subagents.md` stencil and the `sharedPackages` part of `seam_enforcement_test.go`. These docs, stencils and the seam scan were outside the manifest.
