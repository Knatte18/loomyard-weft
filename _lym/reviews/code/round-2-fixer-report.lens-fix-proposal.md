```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposal the fixer carried out (no foreign-script row for a row with no source extension).

The guard change holds: among shipped rows only `none` lists no source extension, so no other hub loses the refusal. The proposal's list of texts to reword was incomplete.

1. **MEDIUM**, `contracts/stencils/loom/loom-fragment-run-limits.md:36-38` (not touched, but made false by the fix): the stencil still says the shell guard refuses every run session the other languages' interpreters.
   - Line 38 reads "and the shell guard refuses a run session the interpreters of every other language."
   - In a `none` hub, the shipped `gate.scoper` default, `Rows` now adds no row, so `python3` (with `deny_python: false`), `node`, `perl` and `ruby` all run.
   - F1's fix listed the Go, docs and template texts but not this one. The stencil is what a run session reads.
   - Line 36 ("a helper in its repository's own language") can stay as a rule. The guard claim on line 38 needs the same source-extension condition, or removal.

2. **LOW**, `docs/languages.md:34` (next to the fixer's edit at lines 26-29): the sentence is now stale.
   - It reads "The shell guard also reads the hub's own row, for the one list a hub's sessions may call: its `script_interpreters`."
   - The guard now also reads that row's `source_extensions` to decide whether to add the foreign-script row at all.

3. **LOW**, `internal/languageconfig/doc.go:42` (the fixer's rewording to pass the comment lint): the sentence is garbled.
   - It reads "refuses Python to a run session of a non-python gate.scoper whose row lists source extensions."
   - A session belongs to a hub, not to a `gate.scoper`. It should say "a run session of a hub whose non-python `gate.scoper` row lists source extensions".

Tool calls:
- One grep over the stencils, `internal/langtable` and `contracts` for texts stating the interpreter limit: my context did not hold the run-limits stencil.

No throwaway repositories created.
