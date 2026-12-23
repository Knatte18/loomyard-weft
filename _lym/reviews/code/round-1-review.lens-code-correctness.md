```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the lym rewrite diff.

**Cases run**

| Function or branch | Case | Result |
|---|---|---|
| `fileTask` | slug taken | correct: refused, names `--slug` |
| `fileTask` | board directory absent | correct: `GetTask` answers not found, then the upsert decides |
| `fileTask`, `locate` | cwd is the hub directory, or a directory below the anchor | refused, but the help text says it works (F3) |
| `divideCommand` | unknown round; target 0, negative, 20000; rate 0 | correct |
| `divide` | no file selected; stencil missing | correct: error, no plan written |
| `workerChoice` | no effort; version pinned; engine without transcripts | correct: refused |
| `SelectFiles` | file gone, symlink, submodule directory, `--include .`, trailing slash | correct |
| `isShort` | 5 lines, 6 lines | correct |
| `takes` (long round) | Python, C#, TypeScript or Rust test file with no docstrings | taken, though the Go reader exempts tests (F4) |
| `Divide` | empty file; file above the target; 21 blocks | correct: own block, second area |
| `ReadBlock` | no plan; name with no dash; empty name | correct: "no plan holds" error |
| `Check` | file deleted; file not in HEAD; doc file | correct |
| `findWorker` | no session; two workers of one block; worker older than the plan | correct |
| `checkTranscript` | streamed records with nil usage; zero-usage provider notice; skill loaded after an edit in one message | correct |
| `checkTranscript` | effort recorded for Haiku | correct: real transcripts carry `claude-haiku-5-5` at `medium` |
| `CommentsOnly`, `readGo` | build constraint, trailing comment, string holding `//` | correct |
| `readGo` | cgo preamble, `// Output:` block | code read as comment (F1) |
| `directivePattern` | prose that names a tool or holds its URL | comment read as code (F2) |
| `grammar.read` | parse error, TSX fallback, empty source | correct |
| `visit` | blank text inside strings; Rust comment that takes its line break in | correct |
| `isDocstring` | module, class and function docstring; comment before it | correct |
| `isDocumented` | declaration below a line that ends in a trailing comment | wrongly documented (F5) |
| `recordToolCalls`, `newTranscriptEntry` | Edit, Write, Skill, no effort field | correct |
| `parsePlan` | `comments` key absent | correct: `none` |
| hubview dev-port loop | port kept; lost once; lost three times | correct verdicts |
| hubview dev-port loop | server does not return after `stop()` | waits with no deadline (F6) |

I worked these by reading the code. I ran no program over the tree-sitter grammars.

**Findings**

**F1. LOW, design. `internal/rewriteengine/comments.go:27` (`directivePattern`), applied at `readGo`.**
- Summary: some Go code that lives in comments passes as comments only.
- `readGo` tests each comment token alone. In a standard example block, `// Output:` matches but the expected lines below it (`// hello`) are separate tokens and count as prose.
- A cgo preamble counts as code only when its first text is `#cgo` or `#include`. One that opens with `#define` or a C declaration does not. In a `//` preamble, every line but the `#include` ones is dropped.
- A worker can therefore change expected output or C code and `check` passes.
- Evidence: `comments.go:27-31` and the token loop in `readGo`. The closing gate run catches most such breaks, hence LOW.

**F2. LOW, design. `internal/rewriteengine/comments.go:29-30` (`directivePattern`).**
- Summary: the alternatives for `#` tools and for `eslint`, `ReSharper ` and the like are not anchored to the comment's start, so ordinary prose reads as a directive.
- `// See https://eslint.org/docs/rules` matches, because `//eslint` occurs inside the URL.
- `// eslint complains about this name` matches as well, and so does a Go comment that mentions `# noqa`.
- Rewriting any of these fails the block with "more than comments and docstrings changed", although only a comment changed.
- Anchoring alone fixes the URL case. The prose case needs a directive's form after the tool name, such as `eslint-` or `eslint `+rule syntax.

**F3. LOW, consistency. `internal/rewritecli/cli.go:66`.**
- Summary: the help of `new` says "It runs anywhere in the hub", but it runs only from a worktree's anchored directory.
- `locate` calls `lymcwd.Resolve`, which refuses any cwd that is not exactly that directory, and any cwd outside a git repository, such as the hub directory.
- Evidence: `internal/lymcwd/lymcwd.go:87-99`.

**F4. LOW, design. `internal/rewriteengine/grammar.go`, `visit` and `isDocumented`; compare `comments.go:104`.**
- Summary: the Go reader exempts `Test` functions from the missing-docstring test, but the four grammar languages have no such exemption.
- Every pytest file with an undocumented `def test_x`, and every C# or Rust test method without a comment, puts its file in the `long` round.
- The worker's prompt then asks it to "write every missing docstring", while the skills say a test function has none.
- The effect is wasted blocks and possibly unwanted docstrings, not a wrong verdict.

**F5. LOW, design. `internal/rewriteengine/grammar.go:171-178` (`isDocumented`).**
- Summary: a trailing comment on the line above counts as the declaration's docstring.
- With `int x; // note` followed by `public void F() {}`, `PrevSibling` of the method is the comment, so `F` reads as documented.
- A file whose only gap is such a declaration is left out of the `long` round. The code compares no rows, though the doc comment says "right above it".

**F6. NIT, consistency. `internal/hubview/run_test.go`, the `if err := <-done` in the new loop.**
- Summary: this wait has no deadline, while the file's `testDeadline` comment says it bounds every wait, and the first server's stop in the same subtest uses it.
- A server that fails to stop hangs the test until the package timeout instead of failing with "Run did not return".

**Tool calls**
1. Searched recorded transcripts for Haiku messages and their `effort` field. My context held samples for Opus and Sonnet only, and the short round runs on Haiku.
2. Read the uses of the hubview clock, the users of the tool kinds, the implementers of `TranscriptReader`, and `lymcwd.Resolve`. My context held none of these bodies.

I created no throwaway repository.
