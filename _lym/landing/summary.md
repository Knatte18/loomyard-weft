# Add `lym rewrite` to file, divide and check a comment and doc rewrite

A repository's docstrings, comments and doc files are rewritten as a whole when its writing rules change.
This adds a small tool for that; agents do the rewriting by instruction, and nothing is rewritten here.

## The commands

- `lym rewrite new` files a draft `sampler` task with code review off, and never releases it.
  The orch role now says to run it when the operator asks for a rewrite, and to release it only on the operator's word.
- `lym rewrite divide short|long|doc` packs a round's files into blocks, one per worker, and the blocks into areas,
  one per lead.
  It stores the plan under `.lym/rewrite` and prints each block's prompt, model and effort.
- `lym rewrite check <block>` passes a block or says why it fails:
  wrong model or effort, a skill not loaded before the first edit, a file never read,
  or a change beyond comments and docstrings since `HEAD`.
  It also prints the worker's peak context, and changes nothing.

The task body points to `contracts/specs/rewrite-coordinator-spec.md`, which tells the coordinator and its leads the rest.
What to do with a failed or crashed block is left to their judgment.

## Design points

- The language table gains a `comments` kind per language.
  Go is read with the standard library, and C#, Python, TypeScript and Rust with one walk over their tree-sitter grammars.
- Directive comments, such as `//go:build` and `# noqa`, and a Go example's expected output count as code.
- A transcript entry now carries its effort, and a tool call can be a file edit or a skill load.
- The role guard now lets every `sampler` session, not only a rewrite's, run `lym fabric merge-in`, `merge-stage`,
  `merge --continue` and `merge --abort` in its own worktree.
- `pattern/PATTERN-test-speed.md` now lets a package that reads source by its grammar link tree-sitter.
- The test stand-ins in `internal/testcover/runner_test.go` now run with `GOGC=off`.
  Under a memory cap the garbage collector could crash without the out-of-memory line, which failed `TestRunAlone/MemoryCapped`.
  `RunAlone` itself can still report such a crash as a plain failure.

## Size

1,500 changed lines in all: 1,208 outside test files and 292 in test files.

## To check by hand

- No rewrite has been run with these commands; the flow test writes the worker's transcript itself.
  Pilot a few blocks to confirm that `check` reads a real worker's transcript.
- The merge-in step in `contracts/specs/rewrite-coordinator-spec.md`: check that the branch it passes to
  `lym fabric merge-in` and the precondition it states match what the command needs.
- `TestTreeSitterLink_OnlyAllowedTestBinariesLinkIt` in `cmd/lym`, whose allowed list gains the two new packages:
  confirm that it passes.

## Merge danger

**Door:** two-way
**Blast radius:** rewrite
