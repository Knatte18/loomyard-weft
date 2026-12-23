```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix's change set against its surroundings and the sets each finding covers.

Sets left unchecked: none. I reran the F6 search (`gate.format`, format step) and a combined F5/F7/F8 prose search. The F7/F8 hits I checked turned up no further member; that second output was truncated, and I relied on the earlier symbol grep for "decides the result" and `CommitMessage`.

1. **LOW**, `internal/gatecli/cardfixer.go:68` (not edited; the fix changed the contract it states). The `format` field comment says it "reports whether it rewrote any". `formatFixerEdits`, which the field wraps, now also returns true when it rewrote nothing but left an unasked change in place (`len(outcome.Rewritten) > 0 || len(unasked) > 0`), and its docstring says so.

2. **LOW**, `internal/gatecli/detachfixer.go`, `rewriteTreeIdentity` docstring. It still says the record is written "so a front joins the re-run over the tree the fixer left". The fix added a call in `settleLiveFixer`, where the run that follows is the first gate run and not a re-run.

3. **LOW**, `internal/gateslot/keynames.go:13` (F6 twin). The comment still reads "formatKey is the gate.yaml key that turns a run's format step on or off." `gateslot/doc.go`, `template.yaml`, `docs/languages.md` and `docs/overview.md` now all say the key also covers the cold fixer's files.

4. **LOW**, `docs/languages.md:85-92`, the F6 edit. The new sentence "The files a card gate's cold fixer leaves are formatted before the gate runs again, uncommitted ones in place." was inserted between the format step's description and its two follow-on sentences. "The gate's pass carries over to the formatted tree." and "That step leaves a file of any language under a `testdata` directory as it is." now read as following from the fixer's formatting, and "That step" has no nearby antecedent. Moving the fixer sentence below those two fixes it.

Tool calls:
- grep for `gate.format` and "format step": F6's set; my context showed only the files the review named.
- grep for "cold fixer" and related phrases repo-wide: F5/F7/F8 prose; my context held only a narrower symbol grep.
- `cat internal/sourceformat/doc.go` and a grep of `cardfixer.go`: the package doc and the kit's field comment were not in context. The package doc still agrees.
- grep for "cold fixer" in code, docs and stencils: rereading the truncated output of the second search.
