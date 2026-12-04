```yaml
lens: code-correctness
outcome: reported
```

Fork lens code-correctness: I ran each function and branch the diff changes and found no correctness defects.

**Cases run:**

- **`TidyPrompt` read step** (`internal/dobbyengine/tidy.go:91`), engine `"claude"`: `ReadForEngine` hits the board-tidy stencil's only bare include, `loom-fragment-no-record-later`.
  `readInclude` reads it as a plain stencil with no engine block, and `StripLeadingComment` drops its header.
  The `## Notes that wait on a live session` text is written in place, and `Fill` then sees no include action. Correct.
- **`TidyPrompt` with an empty engine:** `readInclude` refuses an empty engine only for an engine block (`engineblock.go:145-152`), and the fragment holds none, so this still renders. Correct.
- **`TidyPrompt` when the fragment is missing from the board** (stencils not synced): `writeEngineBlocksInPlace` returns the "includes stencil … which does not exist; way forward: run lym stencil diff, then lym stencil sync" error. `TidyPrompt` wraps it as `dobby: board-tidy prompt: read stencil …`, and `spawnTidy` returns it before it starts anything. Correct: nothing is swallowed and no state is left half-written.
- **`TidyPrompt` header comment:** it carries `{{.X}}` markers but no include action. `writeEngineBlocksInPlace` keeps the header as it stands (`engineblock.go:101-103`), and `Fill` strips it. Correct.
- **`RenderReflectionPrompt`** (`internal/frictionengine/spec.go:78`): `engine` is the same parameter already handed to `editdirective.Directive`. The paths for a set engine, an empty engine and a missing fragment run the same as in the board-tidy case, and the error goes back unwrapped as before. Correct.
- **Darn writer** (seat `darnStencilName`, `internal/darnengine/spec.go:179`): the seat reads its stencil through `ReadSet` (`seatengine/prompt.go:220`). The fragment becomes an entry in the blocks map through `readInclude`, and `FillWith` attaches it. The fragment holds no include of its own, so the one-level-deep refusal (`stencil.go:33`) does not fire, and it holds no marker. Correct, by the same path the sibling `loom-fragment-tooling-names` include already takes.
- **Plan-Write** (seat `planStencil`): same `ReadSet` and `FillWith` path, with the include at the top level of `loom-template-plan`. Correct.
- **Discussion-Write chair** (seat `discussionChairStencil`): the include sits at the chair's top level, so `ReadSet` resolves it as a block. Through `ReadSet` → `readInclude`, the `loom-template-discussion` block has only its engine blocks written in place, with plain includes off. A fragment included from inside that block would therefore reach `FillWith` as an include inside a block and be refused. Placing it on the chair is correct, and the chair's header comment names the fragment without action syntax, so `IncludeNames` and the header-kept path read nothing from it.
- **Sampler** (`internal/samplerengine/spec.go:107`): it already reads through `ReadForEngine`, so the plain include is expanded like its existing `loom-fragment-tooling-names` include. Correct.
- **Registry:** the `entries` row `{"loom-fragment-no-record-later", &LoomFragmentNoRecordLater}` matches the `//go:embed loom/loom-fragment-no-record-later.md` path, so a board seed or sync writes the file `readInclude` looks up. Correct.

**Findings:** none.

**Tool calls:**
1. `internal/darnengine/spec.go:170-225`, `internal/seatengine` `FillWith` call sites and `internal/stencil/stencil.go:30-70`, to confirm how the darn, plan and chair seat stencils are read and rendered. The manifest had the definitions of the stencil readers but not the seat render call or `FillWith`'s refusal of an include inside a block.

No throwaway repositories were created.
