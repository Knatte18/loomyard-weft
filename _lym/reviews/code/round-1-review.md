---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/frictionengine/spec.go:31
    summary: The buildReflectionSpec doc comment still says the prompt is read with stencilstore.Read, but RenderReflectionPrompt now reads it through stencilstore.ReadForEngine.
    fix: "In internal/frictionengine/spec.go, change the doc-comment line of buildReflectionSpec that reads \"The prompt is read from deps.StencilsDir with stencilstore.Read and filled with stencil.Fill.\" to \"The prompt is read from deps.StencilsDir with stencilstore.ReadForEngine and filled with stencil.Fill.\""
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/stencils.go#LoomFragmentNoRecordLater
    summary: The doc comment and the fragment's header claim every brief of a session told to file board notes or issues includes the fragment, which does not hold, since the orch role and the sessions that read the board policy file notes without it.
    fix: "In contracts/stencils/stencils.go, replace the doc-comment line \"// Every brief of a session told to file board notes or issues includes it.\" with \"// A brief that tells its session to file board notes or issues includes it by name.\". In contracts/stencils/loom/loom-fragment-no-record-later.md, replace the header line \"Every brief of a session told to file board notes or issues includes this fragment by name, with no pipeline.\" with \"A brief that tells its session to file board notes or issues includes this fragment by name, with no pipeline.\""
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The change description says the cold fixers and the landing describe writer are told to file no notes, but their stencils carry no such line; they are confined to their own job and file, and no stencil of theirs tells them to file a note.
    fix: "In _lym/landing/summary.md, under Design decisions, Prompts left out, replace \"The cold fixers, the landing describe writer and the retro agent are told to file no notes, so they carry nothing.\" with \"No stencil of the cold fixers or the landing describe writer tells them to file a note, and the retro agent is told to file nothing, so they carry nothing.\""
---

### [LOW] Reflection spec doc comment names the old reader

**Location:** `internal/frictionengine/spec.go:31`
**Issue:** `buildReflectionSpec`'s doc comment says the prompt is read with `stencilstore.Read`. The diff switched `RenderReflectionPrompt` (`spec.go:78`) to `stencilstore.ReadForEngine`, which the prompt now needs to write the fragment's plain include in place, so the comment states a reader the code no longer uses.

### [LOW] Fragment's doc claims a membership the diff does not hold

**Location:** `contracts/stencils/stencils.go:252`, `contracts/stencils/loom/loom-fragment-no-record-later.md:2`
**Issue:** Both say every brief of a session told to file board notes or issues includes the fragment. The orch role files notes (`contracts/orchrole/orch-role.md:175`) and reads the board policy in place of the fragment, as the change description's design decisions say. The comment states a closed set that is false today and that nothing checks.

### [LOW] Change description overstates what the fixer and describe stencils say

**Location:** `_lym/landing/summary.md`
**Issue:** "Prompts left out" says the cold fixers, the landing describe writer and the retro agent are told to file no notes. Only `retro-template-task.md:6` says that. `gatefix-frame-cold.md:18` limits the fixer to its failures and reply, and `landing-template-describe.md:49` to one file; neither says it files no notes. The conclusion, that these prompts need no rule, holds, because none of them tells its agent to file a note.

## Rejected

- Board policy restates the rule instead of referencing the fragment: the board policy is a heddle entry, not a stencil, and cannot include a fragment, so its own bullet is the one way to reach the sessions that read it; the PATTERN index line, the background bullet, the fragment and the board-policy bullet agree.
- Coverage gaps in darn-fragment-make-change, darn-fragment-make-change-gated, shed-template-driver, parent-directive-parent and the landing fixer: the make-change fragments reach the darn writer only beside `darn-template-write`, which carries the rule; the shed driver relays refusals and files nothing; the parent directive goes to parent sessions, which read the board policy; no landing or gatefix stencil tells its agent to file a note.
- Harden's follow-ups (`harden-rubric-review.md:145`): harden lists them for its parent to file, and the parent reads the board policy; the follow-ups are undriven scenarios, not recordings.
- Parts-mode Plan-Write stencils lack the fragment: neither `loom-template-part-writer` nor `loom-template-parts-chair` tells its agent to file a note.
- Merge danger: `two-way` holds, since the diff changes prompt text and two stencil reads and no record format, config meaning or outward push; `stencils` names what the diff can break.
- Engine argument to `ReadForEngine` in `TidyPrompt` and `RenderReflectionPrompt`: each passes the engine its edit directive already uses, and the fragment holds no engine block, so even an empty engine reads it.
