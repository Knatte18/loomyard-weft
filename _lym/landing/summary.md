# Agents file no notes asking to record a case later

Agents kept filing notes that ask to replace a rebuilt or hand-made stand-in with a real recording "the next time" a live session shows the case.
Such a note waits on chance, and the recording it asks for goes stale with the next version of the outside thing.
This change states the rule in the stand-ins pattern and puts it in every prompt and policy that tells an agent to file notes or issues.

## What changes

- **`pattern/PATTERN-test-stand-ins.md`**, The LLM session: a recording rebuilt because no real one was at hand,
  such as events rebuilt from a transcript, stays as it is, marked as rebuilt beside its source.
  Its kind's `tier3` contract test is what replaces it, and no note asks for a recording later.
  The `PATTERN.md` entry carries the same clause.
- **New stencil `contracts/stencils/loom/loom-fragment-no-record-later.md`**:
  never file a note or issue whose work is to record a case from a live session, or to replace a rebuilt stand-in with a recording.
  It is registered in `contracts/stencils/stencils.go` and pinned marker-free in `markers_test.go`.
- **Prompts that include it**: the darn writer, Plan-Write, the Discussion-Write chair, the sampler,
  the board-tidy agent and the friction reflection agent.
- **`internal/heddleengine/board-policy.md`**, Notes: the same rule for the sessions that keep the board,
  which read the board policy rather than a stencil.
- **`internal/dobbyengine/tidy.go` and `internal/frictionengine/spec.go`** read their stencils through `stencilstore.ReadForEngine`
  in place of `stencilstore.Read`, so the fragment's plain include is written in place.
  Neither stencil has an engine block, so the rest of each rendered prompt is unchanged.

## Design decisions

- **One fragment for the spawned prompts, one bullet in the board policy.**
  The rule is stated once for the prompts and referenced elsewhere.
  Every stencil gets it through the one fragment;
  the board policy is a separate channel that the coordinating and board sessions read in place of stencils, so it carries its own bullet.
- **The Discussion-Write chair includes the fragment, not `loom-template-discussion`.**
  The interview prompt is itself a block the chair includes, and a block's own plain includes are not read.
- **Prompts left out.**
  The cold fixers, the landing describe writer and the retro agent are told to file no notes, so they carry nothing.
  Raddle tells the operator what to file by hand, and harden hands its follow-ups to the session that spawned it, which reads the board policy.
  The intake agent turns issues into notes but files none of its own content, and the reflection agent, which files the issues, now carries the rule.

## To check by hand

- Render a darn writer prompt, a board-tidy prompt and a reflection prompt and confirm the `## Notes that wait on a live session` section appears once.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
