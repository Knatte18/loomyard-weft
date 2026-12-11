---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/shuttleengine/subagentbrief.go:8
    summary: SubagentShellDirectoryRule copies the shipped heddle rule lym-shell-directory (rule and alternatives) into a second store, against PATTERN-heddle-instructions and placement-rules.md section 3 (never copy the text)
    fix: "Store the no-cd rule once. Add to internal/heddleengine an exported function that returns the rule line of the shipped entry `lym-shell-directory` (the text after its heading in shipped.json), read from the embedded shipped store. Drop internal/shuttleengine/subagentbrief.go, and in claudeengine/subagents.go#subagentEffortText (or wherever F2's fix moves the sentence) and codexengine/subagents.go#subagentPassage build the brief sentence as a short lead-in naming the fresh subagent's brief followed by that function's text. Both engine packages already import heddleengine (claudeengine/manifest.go, codexengine/manifest.go), so no new import edge arises there; whether the root package internal/shuttleengine could import heddleengine without a cycle is unverified, so keep the composition in the engines. Update the noCDBrief const in claudeengine/subagents_test.go to the new composed wording. The goal asks to state the rule in the brief; this keeps that while the text lives in one place."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/codexengine/subagents.go#subagentPassage
    summary: The no-cd brief rides on the effort sentence, so a Codex session whose agents effort codex.efforts does not list, and a Claude session with no agents effort, spawn subagents with no no-cd brief
    fix: "Emit the no-cd brief sentence independently of the effort. In codexengine/subagents.go#subagentPassage, return the brief sentence alone (plus the skills sentence when skills is non-empty, per the existing wording) when effort is empty, instead of returning \"\"; update its doc comment's 'It returns \"\" for an empty effort.' and the sentence 'Then comes the subagent passage when agents.yaml gives the role an effort.' in codexengine/codexengine.go (Prepare doc, around line 150). In claudeengine/subagents.go, move the brief sentence out of subagentEffortText into subagentPassage so it is present whether or not subagentEffortText returns \"\" and whatever the TTL; update both functions' doc comments ('It returns \"\" when it has neither to say.') and claudeengine/doc.go:497-498. In codexengine/prepare_test.go#TestPrepare_SubagentTerms the passage is built only when tt.wantEffort is non-empty; make the EffortCodexDoesNotList and NoEffortForTheRole rows expect the passage item holding the brief sentence. In claudeengine/subagents_test.go no row runs without an agents effort; whether templateAgentsConfig can be varied to give none is unverified."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/subagentbrief.go:8
    summary: "The sentence opens with 'Its brief', right after a clause about a fork, so 'Its' reads as the fork; it describes the brief instead of telling the session to write the rule in, and it never says 'fresh', though summary.md claims the sentence names fresh subagents only"
    fix: "Reword the brief sentence (wherever F1 leaves it) so its subject is explicit and the sentence is an instruction, e.g. 'Write into the brief of each fresh subagent that it never runs `cd` and reaches another directory through ...' with the alternatives from the single source F1 sets up. Update the noCDBrief const in claudeengine/subagents_test.go and the 'never to `cd`' probe in codexengine/prepare_test.go:1209 to match."
  - id: F4
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md:4
    summary: The goal asks to check first whether the subagents' briefs already carried the rule; the summary asserts a fresh subagent does not reliably get it without saying what was checked per engine
    fix: "In _lym/landing/summary.md, state what was checked and its outcome per engine: whether a Claude Code Agent-tool subagent loads CLAUDE.local.md (where heddleengine/shipped.json entry lym-shell-directory, target agents-file, renders the rule) and whether a Codex spawn_agent child reads AGENTS.override.md. If the check was not made, drop the claim 'A fresh subagent does not reliably get it' and say the brief sentence is added as reinforcement."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:845
    summary: The overview says the appended prompt names the effort and the skills a subagent's brief names, and omits the no-cd brief the diff adds to the same passage
    fix: "In docs/overview.md line 845, extend 'tells the session the explicit `effort` each Agent tool call takes and the skills a subagent's brief names' to also say that each fresh subagent's brief forbids `cd`."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/engine/claude/darn-subagents.md:8
    summary: The role stencils list what to take from the subagent passage (the effort and the skills) and leave out the new no-cd brief, so a Darn writer following the list may omit it
    fix: "In contracts/stencils/engine/claude/darn-subagents.md:8, contracts/stencils/engine/codex/darn-subagents.md:8 and contracts/stencils/engine/claude/assist-fan.md:7, extend the list of what each call or prompt takes from the subagent passage to include its no-cd brief, e.g. 'and each prompt the skills and the no-cd brief, that the subagent passage ... names'."
---

### [BLOCKING] The no-cd rule text is copied into a second store

**Location:** `internal/shuttleengine/subagentbrief.go:8`

**Issue:** `heddleengine/shipped.json` entry `lym-shell-directory` already holds "Never `cd`: reach another directory through an absolute path, `git -C <dir>` or `env -C <dir>`." The new constant restates the rule with the same alternatives as a Go literal.
PATTERN-heddle-instructions ("Placing an instruction") and `internal/heddleengine/placement-rules.md` section 3 say a rule stands in one place and, when no carrier reaches exactly the agents it concerns, the loading is fixed and the text is never copied.
No `Pattern-Departure:` trailer is on cc380ea65.
The goal asks to state the rule in the brief; the constraint wins over the goal's way of doing so where they conflict, and sourcing the text from the one shipped store satisfies both.

### [MEDIUM] The no-cd brief is gated on the effort

**Location:** `internal/shuttleengine/codexengine/subagents.go#subagentPassage`

**Issue:** Codex `subagentPassage` returns "" for an empty effort, and `subagentEffort` returns "" both when agents.yaml names no effort and when `codex.efforts` does not list it (`codexengine/subagents.go:22-26`), so a config mismatch that only warns about effort silently drops the no-cd brief.
On Claude, `subagentEffortText` returns "" when `ModelEfforts` gives no fallback (`claudeengine/subagents.go:74-77`), so `subagentPassage` then carries only the gate rule or nothing.
The rule is unrelated to effort; the summary's "appears whenever the passage names an effort, which the shipped agents config always does" does not cover the Codex path.
Fork and scope lenses raised the same defect; merged here.

### [LOW] "Its brief" reads as the fork, and is a description, not an instruction

**Location:** `internal/shuttleengine/subagentbrief.go:8`

**Issue:** Composed at `claudeengine/subagents.go:87-89` and `codexengine/subagents.go:36-37`, the sentence follows "a fork subagent shares your effort and takes none." or "a `fork_turns: \"all\"` fork shares your effort and sets none.", so the nearest antecedent of "Its" is the fork.
The doc comments and the summary say the sentence targets each fresh subagent and tells the session to put the rule in the brief, but the text says neither "fresh" nor asks the session to write anything.

### [LOW] The "check first" step of the goal has no recorded outcome

**Location:** `_lym/landing/summary.md:4`

**Issue:** The goal says the note does not show whether the subagents' briefs already carried the rule, "so check that first".
The summary asserts "A fresh subagent does not reliably get it" with no account of what was checked, and the commit message is silent on it.
The heddle `agents-file` target already renders the rule into `CLAUDE.local.md` and `AGENTS.override.md`.

### [LOW] docs/overview.md omits the no-cd brief

**Location:** `docs/overview.md:845`

**Issue:** The overview's description of the appended prompt lists the effort and the skills only, while `claudeengine/doc.go:497-498` was updated to add the no-cd brief.

### [LOW] Role stencils omit the no-cd brief from what they take from the passage

**Location:** `contracts/stencils/engine/claude/darn-subagents.md:8`

**Issue:** The Claude and Codex `darn-subagents.md` stencils and Claude `assist-fan.md:7` tell the writer to give each call the effort and each prompt the skills that the subagent passage names; the no-cd brief is not in that list, and the original slip happened in a Darn-Write row.

## Rejected

- Import of `internal/shuttleengine` from the engines: many engine files already import the root package (`accountadmit.go`, `audit.go`), and the seam scan governs only concrete-engine imports; not a defect.
- Comment claim "A fresh subagent may not receive the session's instruction files" in `subagentbrief.go`: hedged and true for some Claude subagent types; the missing per-engine check is F4.
- `claudeengine/testdata/settings-golden.json` and the parity manifest: the golden is the settings document, not the prompt, and manifest items match by `SubagentPassageKey`, so neither needed updating.
- `codexengine/codexengine.go` Prepare doc around line 150: describes when the passage appears, not its content; it changes only under F2's fix, which names it.
