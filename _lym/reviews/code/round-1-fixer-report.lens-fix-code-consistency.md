```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set against its siblings, docs and tests.

**Sets left unchecked:** none. F4 (statements of the runner list) and F5 (statements of the rule) were covered by one repo-wide search. It found no other statement in code, docs or stencils outside `shellwords.go`, `cluster.go`, `doc.go` and `_lym/landing/summary.md`; the `shellguard` and `fabricengine` heredoc handling are separate scanners.

**Findings:**

1. **LOW**, `_lym/landing/summary.md`, the rewritten intro sentence "The exception is a command whose bodies may be run as shell code".
   - It names one exception, but the code and the same file's design bullets have three.
   - A body with no end line is read because the delimiter may be misread, not because anything may run it. An unquoted body holding `$(` is the third case.
   - `cluster.go` and `doc.go` both say "three cases".

2. **LOW**, `cluster.go` (new comment near line 154), `doc.go:290` and the `splitShellSegments` doc comment: "or is a command name the audit cannot read".
   - `mayRunShellCode` also counts any `$` or backquote word behind a wrapper (`sudo`, `env`, `timeout`, `xargs`, …). In `env X=1 cat "$f" <<E`, `"$f"` is no command name, yet the body is read.
   - Only the `mayRunShellCode` comment and `summary.md` state the wrapper rule. F5 asked for the statements to match the code.
   - The over-read is safe.

Outside my lens, for the correctness check: a runner that is a redirect target, as in `cat <<E > >(sh)`, is dropped from the segment words (`dropNextWord`). Its body now goes unread. I did not run this case.

Tool calls:
- `git grep` for statements of the here-document rule and users of the new identifiers: my context held only the `burlerengine` files, not the rest of the repository.

No throwaway repositories created.
