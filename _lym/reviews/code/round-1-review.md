---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/arras-second-plan-review-worth.md:3
    summary: The change acts on the arras-second-plan-review-worth study (solid kept only for boundary-crossing arras parts) but leaves its preamble and index entry at status open, against PATTERN-research-preamble.
    fix: "In docs/research/arras-second-plan-review-worth.md's yaml preamble set `status: acted-on` and replace `outcome` with one line saying what was acted on: parts filed from a Sketch run light, and only an arras part whose change crosses a trust or process boundary (tenting, the broker, release, the farm) keeps solid, the second Plan-Review round it buys; leave the rest of the report as it is. In docs/research/README.md, rewrite the `Outcome:` line under the `arras-second-plan-review-worth` entry (line 75) to the same outcome, opening with none of the words open, declined or superseded, as an acted-on entry must. cmd/lym/researchpreamble_test.go checks that the two agree."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/raddle/raddle-template-agent.md:98
    summary: The template still tells raddle to give a docs-only part `docs`, a study part `research` and a run-only part `driver`, while the new profile bullet and the `profile-not-allowed` check refuse every darn part not on `light`.
    fix: "Delete the two lines at contracts/stencils/raddle/raddle-template-agent.md:98-99 (\"A part that only writes docs takes `docs`, ...\" and \"A part that only runs things, ... takes `driver`.\"), keeping the bullet's first two lines on where docs go, so the template's one profile rule is the \"Give every part the profile `light`\" bullet the Goal asks for. The spec's `profile` bullet already names only light and solid and needs no change."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "The change description calls the door two-way with blast radius board, but the diff changes what profiles.yaml's `defaults` entry means (a discussed task naming no profile no longer takes it) and refuses board writes and raddle approvals that passed before, which reach run seeding as well as the board."
    fix: "In _lym/landing/summary.md's `## Merge danger` section set the line to `**Door:** one-way`, since the diff changes what the `defaults` config entry means for a discussed task, and set `**Blast radius:** hub`, since the diff can break board releases, raddle approvals and the profile every discussed run seeds with. Keep each line to the one word the format allows."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/orchcli/rolerequests.go:152
    summary: A tapestry or motif task naming no profile is seeded with its recipe default, then flagged discussed by its own Discussion approval mid-run, after which the orch's role requests resolve it to light, a block its pair was never seeded with.
    fix: "In internal/orchcli/rolerequests.go profileRunSettings, pass the discussed flag to TaskProfile only for a recipe whose run holds no Discussion of its own, so a tapestry or motif run whose own Discussion set the flag mid-run keeps resolving to the default it was seeded with; loomrecipe.DiscussionApprovalRow(recipe) reports whether a recipe holds that row. Unverified: whether orchcli may import internal/loomrecipe under PATTERN-leaf-packages and the import rules; if it may not, raise the gap to the parent instead. Do not key the choice on task.Status, since a released discussed arras task naming no profile was seeded light and must keep resolving to light. Add a row to the releasedRunSettings table test for a running discussed tapestry task naming no profile, expecting the default's block."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/runprofile/doc.go:18
    summary: Doc comments and docs still say a task naming no profile takes its recipe's default, which a discussed task no longer does.
    fix: "Add the discussed-task case (light when light holds a block for the recipe) to each of these, or reword them to say the task takes the profile the run profiles resolve for it: internal/runprofile/doc.go:18, internal/runprofile/template.yaml:7, internal/battenshed/deps.go:36 and :370, internal/fabriccli/roleguard.go:170, internal/boardengine/render.go:1009, docs/overview.md:650."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/doc.go:99
    summary: The package doc still says loom's first-start refusal names the re-run as tapestry; noStoredRecordStartRefusal now names motif.
    fix: "In internal/loomcli/doc.go:99 replace \"naming the re-run as tapestry\" with \"naming the re-run as motif\"."
---

### [BLOCKING] Research study acted on but left open

**Location:** `docs/research/arras-second-plan-review-worth.md:3`

**Issue:** The record's `Added after Discussion` entry rests on this study, and the diff builds it: only a boundary-crossing arras part keeps `solid`.
The study's preamble still reads `status: open` with outcome "nothing has yet acted on the study", and `docs/research/README.md:74-75` is unchanged.
`PATTERN-research-preamble` requires a change that acts on a study to update its preamble and index entry in the same change.

### [MEDIUM] Template keeps docs, research and driver profiles the checks now refuse

**Location:** `contracts/stencils/raddle/raddle-template-agent.md:98`

**Issue:** Lines 98-99 tell raddle to give docs-only, study and run-only parts the `docs`, `research` and `driver` profiles.
The new bullet above says every part takes `light` and "The checks refuse any other profile", and `sketchProfiles`'s `default:` case refuses each of those on a darn part.
A raddle run following the template is refused by its own checks.

### [MEDIUM] Merge danger understates door and blast radius

**Location:** `_lym/landing/summary.md#Merge danger`

**Issue:** `TaskProfile` changes what `profiles.yaml`'s `defaults` entry means: the template header and `runprofile/doc.go` define it as the profile a task naming none takes, and a discussed task now bypasses it.
The rubric counts a changed config meaning against a `two-way` call.
The diff also refuses board releases and raddle approvals that passed before and changes seeded run settings, which reach further than the board.

### [LOW] Orch role requests re-resolve a running tapestry or motif task to light

**Location:** `internal/orchcli/rolerequests.go:152`

**Issue:** Seed-Child seeds a tapestry or motif task that names no profile with its recipe default.
Its Discussion approval then stores the record (`loomcli/decision.go` storeRecord → `boardengine/decision.go:71`), setting `Discussed`.
From then on `profileRunSettings` resolves the running task to `light`, so `releasedRunTurnsOn` judges role keys against a block the pair does not hold.
In the shipped template light and solid differ only in bounce counts, so the effect needs a hub-tuned profile; hence LOW.

### [LOW] Stale "recipe's default" wording

**Location:** `internal/runprofile/doc.go:18`

**Issue:** Several doc comments and `docs/overview.md:650` still state the old resolution rule, now false for a discussed task naming no profile.

### [LOW] loomcli package doc still names tapestry

**Location:** `internal/loomcli/doc.go:99`

**Issue:** The package doc describes the first-start refusal as naming the re-run as tapestry; the refusal now names motif.

## Rejected

- Code-correctness lens's suggested fix of keeping `Default` whenever `task.Status` is non-nil: a released discussed arras task naming no profile was seeded light, so that rule would misread it the other way; F4 carries a recipe-based fix instead.
- Code-scope lens: no findings; its trace shows every change maps to a Goal point or the post-Discussion entry, the board-policy "never set `recipe: arras`" line included, under the rule that arras runs only after a motif.
