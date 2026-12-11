## Goal

```markdown
## What the operator decided (2026-12-11)

lym formats the source files a run changed in every language it supports, with no agent turn, as Go formatting is today.
Only formatters, never linters or lint fixes:
a formatter keeps the code's behaviour, while a lint fix such as import sorting can change it.

- lym formats as its own step where a row ends, before the gate lym runs for that row and before the row's commit.
- An agent's own `lym gate test` calls do not format, so no file changes under an agent mid-work
  and no agent spends a turn or a read on a formatted file.
- The step rewrites only the files the worktree changed.
- Formatting never fails the gate, and the gate never checks formatting.
- A tree that differs from a green tree only by the step's formatting keeps that green result, with no tier run again,
  since a formatter keeps behaviour.

## The formatters

- Python: `ruff format`.
- Go: `gofmt`, as `lym loom fmt` does in-process today; never `goimports`.
- TypeScript: prettier or `biome format`, whichever the repository's `package.json` declares; none when it declares neither.
- C#: `dotnet format whitespace` only, never `style` or `analyzers`.

Each tool comes from the worktree's own environment, such as `.venv` through uv or `node_modules`, never a tool lym downloads.
A missing tool skips that language's formatting and says so in the row's output.
The repository's own tool config, such as `pyproject.toml` or `.prettierrc`, decides the style.

## What lym has now

- `langtable.FormatterKind` names one formatter, `go-format`, run in-process by `lym loom fmt <file>` (`internal/loomcli/fmtverb.go`).
  Every other language row names `none`.
- The engines' edit directive tells an agent to fix a Go file's formatting with `lym loom fmt`.
- The green carry (`.lym/gate/green.json` in a worktree) keys on the tree, so any rewrite after a green gate drops the carry today.

## Left to the run

- Where the step hooks into the rows' gate and commit, and how the carry recognises a formatting-only difference.
- Calls that skip the step, such as a temp checkout, red-first on the base's code and an `-overlay` call.
- Whether the edit directive still names `lym loom fmt` once lym formats on its own.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F12 (class decision, severity MEDIUM, open in rounds 2)
  - finalize-ignores-format-carry (class design, severity MEDIUM, open in rounds 1, 2)
  - gofmt-removal-trailer-unmeasured (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-bc9b1c -->
- Ruled by arbiter on 2026-12-11, on finding F5, at round 1 at Code-Bouncer of run language-format-lint: In scope, per the operator decision that a formatting-only tree keeps its green result with no tier run again. In internal/gatecli/green.go, formattedCarries keeps RanOnTree from the entry it copies instead of setting it false, so Finalize's exact-tree lookup takes a pass that ran on the tree the format commit started from. A copied entry that was itself an inert carry keeps RanOnTree false, so Finalize still takes no inert carry. Add that case to the green_test row that today asserts the exact-tree lookup finds nothing, and correct the formattedCarries and exactTreeOnly doc comments to match.
<!-- /lym:ruling arbiter-r1-bc9b1c -->

<!-- lym:ruling arbiter-r1-fb5b4b -->
- Ruled by arbiter on 2026-12-11, on finding F6, at round 1 at Code-Bouncer of run language-format-lint: Keep the removal of TestGofmt_ModuleFilesAreFormatted and its Loosened-Check trailer as they are. The operator decided the gate never checks formatting, and that decision is the cause of the removal. No measured cause exists to add, so this leaves no fixer work.
<!-- /lym:ruling arbiter-r1-fb5b4b -->

<!-- lym:ruling arbiter-r2-a361ce -->
- Ruled by arbiter on 2026-12-11, on finding F12, at round 2 at Code-Bouncer of run language-format-lint: Keep the removal of TestGofmt_ModuleFilesAreFormatted and its Loosened-Check trailer as they are, as ruling arbiter-r1-fb5b4b says; the operator decision that the gate never checks formatting is the removal's cause, no measured cause exists, and this ruling closes the held finding with no fixer work.
<!-- /lym:ruling arbiter-r2-a361ce -->

<!-- lym:ruling arbiter-r2-afeb55 -->
- Ruled by arbiter on 2026-12-11, on finding F11, at round 2 at Code-Bouncer of run language-format-lint: Answered by the fix in place at a6dcfa9e1 (commit c0df1439c); formattedCarries keeps RanOnTree from the copied entry as ruling arbiter-r1-bc9b1c asked, the test covers both the carried pass and the inert carry, and no further fixer work is left.
<!-- /lym:ruling arbiter-r2-afeb55 -->
