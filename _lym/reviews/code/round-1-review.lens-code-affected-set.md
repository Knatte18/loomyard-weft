```yaml
lens: code-affected-set
outcome: reported
```

Task: run the code-affected-set lens over the diff to `PATTERN.md` and `pattern/PATTERN-lym-files.md` in commit 244b85d20.

**Affected set per change**

- **Entry line in `PATTERN.md:16` and the summary line in `pattern/PATTERN-lym-files.md:3`.** Covered.
  - The two lines match word for word, as the diff pieces show.
  - Searching `.go`, `.md`, `.yaml` and `.tmpl` files outside `.lym`, `_lym` and `docs/research` for the old wording found only the pattern file, so no fixture or stencil holds a copy.
  - The rendered constraints in instruction-1 come from `PATTERN.md` at call time and already carry the new line.
- **Durable and ephemeral state rule line (`pattern/PATTERN-lym-files.md:7`) and the new "The last two bullets below name the exceptions." sentence (`:12`).** Covered.
  - The last two bullets are the heddle/`.heddle` bullet (`:47-52`) and the new confined-out bullet (`:53-57`). They match the two "bar" clauses of the Rule line.
  - The "Single declarer" section (`:61-62`) is not affected.
- **New Machine-wide state text (`:66`, `:71-72`, `:84-91`).** Covered.
  - Hash8 naming matches `internal/reedengine/panebin.go:350-359` (`LaunchScriptDir`) and `internal/standalonestate/standalonestate.go:96`.
  - The guarded path matches `internal/shuttleengine/tenter.go:295`, and that doc comment at `:273` still reads right.
  - Teardown deletion matches `internal/reedengine/lifecycle.go:973` and `internal/pairteardown/reedsession.go:116-125`.
- **`lymdirs` comments on `ReedLaunchDirName`.** Covered: `internal/lymdirs/doc.go:16` and `internal/lymdirs/dirs.go:185-189` describe the placement and why it sits outside the worktree. Neither calls it an exception or a departure, so the change forces no edit there.
- **Other docs.** Covered.
  - `internal/shedengine/doc.go:106` cites the pattern only generically.
  - `docs/sandbox-howto.md:30` and `docs/benchmarks/test-redundancy.md` mention launch scripts without placement claims the diff contradicts.
  - The research study `docs/research/loom/lym-state-map-2026-11-15.md:56,404` cites the `.lym` dependency rule, which the diff leaves unchanged. The change does not act on that study, so `PATTERN-research-preamble` asks for no preamble update.
- **Stencil wording.** Not applicable: the diff changes no stencil.
- **Declared PATTERN changes landed.** Not applicable: the directive declares none.
- **Commit messages and departures.**
  - Commit 244b85d20 carries no `Pattern-Departure:` trailer and needs none, since it moves the pattern to cover the placement.
  - The old trailer on 282bc4fe3 stays in history; the change description's design decision explains how it was handled.
- **The repository's own rules.** No affected doc is left wrong under `PATTERN-code-conventions` or `PATTERN-lym-files`.

**Findings**

None.

**Tool calls**

1. Grep for other copies of the old entry and Rule wording, tests reading `PATTERN.md`, and the `shedengine/doc.go` reference. The manifest held no search of other quoters of the changed text.
2. Grep of the research study's preamble and references, and of docs naming the launch directory or launch scripts. The manifest did not cover docs outside the pattern files.

I created no throwaway repositories.
