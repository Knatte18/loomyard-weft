```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1–F6 change set against its surroundings.

Findings whose set I left unchecked: none.

1. **LOW**: `_lym/landing/summary.md`, "What changes" (the move bullet). It still says "`cluster.go` drops from 1005 to 916 lines". This fix added lines, and `wc -l` now gives 927. The figure should be updated or dropped.

2. **LOW**: `_lym/landing/summary.md`, "Tests" and "The error names the directory". The "Tests" section was not updated for the new rows. It also omits that the old "relative -C under an anchored cd" row now expects the command to be counted. The error bullet still says "a path through a variable the audit cannot resolve". The message is now "a path holding a $ the audit did not expand", and there is a new "climbs above its ~ or $ anchor" case.

3. **LOW**: `internal/burlerengine/cluster.go:159` and `internal/burlerengine/doc.go:277-286`. Both say a variable set earlier in a `NAME=value` segment is expanded. Neither mentions the F2 exception: an unquoted reference to a value holding whitespace or a glob character stays unexpanded. Only the `expand` doc comment and the change description state it.

4. **LOW**: `internal/burlerengine/shellwords.go`, the `shellSegment.persists` comment. It lists false cases as "after a &&, a || or a pipe, and before a pipe or a &". The code is also false for a segment opened by `&`, because `sequences(opener)` excludes it, so `a & d=x; git -C $d …` forgets `d`.

The other sets agree:
- **F1 and F5 fork rule:** both stencils carry the same added sentences. A search for `gitcheck-` and `NAME=value` found no third copy of the fork rule.
- **F3:** all four sites the review named go through `rootContaining`, or through `record`'s own `$` check.
- **F4:** every form the review listed is handled.
- **F6:** a search found no other copy of the old error text.

Tool calls:
- Grep for `gitcheck-`, the old message text and `NAME=value`: my context did not show whether other copies of the fork rule or message exist.
- Grep of docs and contracts for descriptions of the audit's directory rules (no hits): my context showed only the files the findings named.
- `wc -l internal/burlerengine/cluster.go`: my context held the pre-fix line count only.

I created no throwaway repositories.
