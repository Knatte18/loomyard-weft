```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: I checked everything outside the changed lines that the diff's changes reach. All of it is covered, and I have no findings.

**Per change, the set found:**

- **New notice text from `dryLaneLine`** (`internal/dobbyengine/starts.go:351-376`).
  - Its only reader is `TestStartReady_DryFastLane` (`internal/dobbyengine/starts_test.go:1038-1039, 1075`), which the diff updates. Covered.
  - Nothing else matches the old line "the fast-lane project has no released task…" or the "propose its next task" way forward, in Go or in prose. That search excluded `_lym/reviews`, `.lym`, `.scratch` and `.git`, and nothing was left stale.
  - Docs that describe the notice:
    - `internal/dobbyengine/doc.go:113-118` is updated to name the runs going and the waiting tasks with what they wait on. Covered.
    - `docs/overview.md:914` is updated the same way. Covered.
    - `plugins/ly/skills/board/SKILL.md:200` describes only the fast-lane start order, which the diff leaves alone. Nothing is stale there.
  - Other text about dry lanes describes the episode and failure handling, which the diff leaves alone, so it is still correct. That covers the `State.DryLanes` comment (`internal/dobbyengine/state.go:64`), the `lanePost` comment (`internal/dobbyengine/loop.go:438`), the `startReady` doc (`internal/dobbyengine/starts.go:115`) and the `noticeDryLanes` doc and logs (`internal/dobbyengine/starts.go:312-345`).
- **`projectRunGoing` now delegates to the new `runGoing`** (`internal/dobbyengine/starts.go:285-303`).
  - Its signature is unchanged, and its one caller, `startReady` (`internal/dobbyengine/starts.go:184`), is untouched.
  - Its run-going rule is the same: a listed run not done whose entry has not ended, or a pass in flight. The rule's wording moved onto `runGoing`'s doc, so the docs still match.
  - `TestStartReady_FastLane` (`internal/dobbyengine/starts_test.go:978`) still exercises it through `startReady`. Covered.
- **New `runGoing` helper.** It has two callers, `projectRunGoing` and `dryLaneLine`. Its data comes from the `flights` map (`internal/dobbyengine/loop.go:482`) and `d.runs`, the same data the old loop read.
- **Repository rules:**
  - The only output the diff changes is a notice string the orch reads. The diff adds no record, config key, stencil, spec or CLI, so the PATTERN entries for config keys, stencils, tolerant records and refusals don't apply.
  - No `PATTERN.md` change is declared and none is needed.
- **Commit message** (`11c1ae62c`): it carries no trailers and needs none. It has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:`, and this is an enhancement, not a bug fix.

**Findings:** none.

**Tool calls:**
1. A search of the whole repository for wording that describes a dry lane or dry notice. I needed it to find docs, stencils or specs outside the Go grep the parent ran.
2. A list of the files that mention "fast-lane" anywhere. I needed it to find any skill or stencil prose the earlier grep's file filters missed.
3. A read of the fast-lane passage in `plugins/ly/skills/board/SKILL.md`. That file only showed up in call 2.

I created no throwaway repositories.
