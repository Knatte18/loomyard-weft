```yaml
lens: fix-proposal
outcome: reported
```

Task: I challenged the proposals the fix carried out as proposed (F1–F9).

List of proposals challenged: F1, F2, F3, F4, F6, F7 and F8 are covered below. I built no breaking case for F3, F5, F7 or F9.

1. **MEDIUM**: `rewrite-coordinator-spec.md`, `## A checker` step 4, "Format a Rust file through `rustfmt`'s standard input" (F2 carried into F1's hand formatting).
   - The step gives no way to get the result back into the file. `rustfmt < f.rs > f.rs` empties `f.rs` before `rustfmt` reads it, so the source is lost.
   - In a lym session the shell guard also refuses a redirect into a source file, so the agent cannot take the obvious route.
   - Without `--edition`, standard input is parsed as 2015, so an `async fn` file fails to parse. The step names no edition.
   - Step 6 ("format by hand each file whose note says its formatter would change code") depends on this same step for Rust.

2. **MEDIUM**: spec section 4, "That subagent formats each source file it edited with its language's own tool" (F8).
   - For Rust, `rustfmt <file>` also rewrites the modules the file declares. That is the F2 hazard, and the warning about it stands only in the checker's step 4.
   - The subagent reports only "the files it changed" and the coordinator commits those. A module rewritten by `rustfmt` can be left dirty, and `lym fabric merge-in` then refuses the worktree.

3. **LOW**: spec step 4, "put back every change of code" (F4), against step 6, which keeps a hand formatting that `check` reads as code.
   - A later checker of the same uncommitted files runs `check`, for example after an open point or in a repeated pilot (F7 now leaves pilot files uncommitted until approval).
   - `check` then says `more than comments and docstrings changed` for the kept formatting, with no formatter note, because it does not format such a file. Step 4 tells that checker to put the formatting back.

4. **LOW**: `grammar.go` `isLayoutComma`, `>` among the closers (F1 as proposed).
   - In a `.tsx` file, `<T,>(x: T) => x` changed to `<T>(x: T) => x` is a syntax error in TSX.
   - `read` tries the TypeScript grammar first, which parses both without error, so `CommentsOnly` now answers true and `check` passes the break. This follows from the grammar order in `read`; I did not run it.

One thing I checked and cleared (F2): `rustfmt` config warnings go to stderr, so they cannot end up in the rewritten file.

Tool calls: one. I ran `rustfmt` on standard input with unstable `--config` options and stderr discarded, because my context showed warnings and output merged into one stream. I created no throwaway repository.
