# Add lym rewrite, the tools of a rewrite of comments and docs

`lym rewrite` holds the tools for rewriting a whole repository's docstrings, comments and doc files by many agents.
An agent coordinates the rewrite, and the code only divides the work and checks it.
Nothing in this repository is rewritten here.

- `lym rewrite new` files a draft sampler task whose body points at one shipped text, `rewrite-coordinator-spec`.
  That text covers the agreement with the operator, a pilot per round, the leads, the sample check and the commits.
  The orch role says when to run the verb, and that the release waits for the operator's word.
- `lym rewrite divide short|long|doc` packs a round's files into blocks, one per worker, and neighbouring blocks into areas,
  one per lead.
  It stores the plan as `.lym/rewrite/<round>.json` in the worktree and prints each block's prompt, model and effort.
  `--include`, `--exclude`, `--model`, `--target` and `--rate` change the defaults, and generated files are left out.
- `lym rewrite check <block>` passes a block or lists why it fails: a message on another model or effort,
  a skill not loaded before the first edit, a file never read, or a source file changed in more than comments and docstrings.
  It also prints the worker's peak context, and it changes nothing.

## Design decisions

- What to do with a block that fails, or whose agent crashed, is left to the lead's and the coordinator's judgment.
  Their text gives no procedure for it, and no code handles it.
- A language row names a `comments` kind.
  Go is read with the standard library, and C#, Python, TypeScript and Rust by one walk over their tree-sitter grammars,
  so `go.mod` now lists those grammars as direct requirements, at the same versions.
- A directive comment, such as `//go:build` or `# noqa`, counts as code.
  Directives are matched by a pattern in `internal/rewriteengine/comments.go`, so one it lacks passes as a comment.
- The check finds a worker by the first line of its prompt, among the fresh subagents of the worktree's sessions
  that started after the plan was made.
  `divide` therefore refuses a model whose engine has no readable transcripts, or a model spec without an effort.
- Transcript entries now carry the effort, and file edits and skill loads are tool kinds of their own.
- The worker's prompt asks for its skills itself, since a lead starts it as a subagent and no launch spec reaches it.
- Test fixtures are not left out by the code; the coordinator's text has them excluded by path.

## Size

1,499 changed lines: 1,192 in production code, docs and instruction texts, and 307 in test files.

## Tests

- `TestCommentsOnlyTellsCommentsFromCode` in `internal/rewriteengine` is a table over the five languages.
- `TestRewriteFilesDividesAndChecks` in `internal/rewritecli` is the flow through all three verbs on a test hub.
- `TestRun/DevServeKeepsItsOwnPortAndTheDevMarks` in `internal/hubview` failed when another process took the port
  a dev server had freed.
  It now starts up to three servers in a row, and fails only when none keeps its predecessor's port.
- No rewrite was run with real agents, so the default `--rate` is unmeasured; the pilot sets it.

## Merge danger

**Door:** two-way
**Blast radius:** rewrite
