```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the code this diff changes. I traced the code by reading it and executed nothing.

**List: function or branch, case run, result**

`RenameScribeSkills`, `internal/languageconfig/reinterpret.go`:
- Absent file: `Rewrite` is not called and only the marker is written. Correct.
- Empty or header-only file, the state of most local hubs: yaml.v3 leaves the document node at kind 0, `skillsNode` returns nil, and the bytes come back unchanged with no lines. `document.Content[0]` cannot panic, because a parsed document always has a child. Correct.
- `skills: ['scribe:golang-comments', 'scribe:golang-testing'] # … scribe:golang-comments`: renamed as text, nothing dropped, so the text returns without re-encoding. Correct.
- Python hub's flow list with a build skill: renamed, build entry dropped, re-encoded with the other keys kept. Correct.
- New name beside the old one, in either order: listed once, at the first position. Correct.
- Duplicate `-code` entries with no old name in the file: left alone, since `renames` is 0. Correct.
- Name at end of file, adjacent names separated by a comma or a space, and a longer name such as `scribe:golang-comments-x`: correct.
- `skills` null, scalar or missing, or a top-level list: text rename only. Correct; load judges the shape.
- Flow list holding only build skills, with a trailing comment: becomes `[] # comment`. Correct.
- **Block list holding only build skills, with a comment on the `skills:` line: wrong, finding 1.**
- **Dropped entry that carries its own comment: the comment is lost, finding 2.**
- Unparseable file: the error is wrapped, reaches the walk as a `FileError`, and no marker is written. Correct.
- Encode or close failure: returned wrapped. Correct.
- Second run over its own output: unchanged in every case that yields valid YAML. Correct.

Other changed code:
- `skillsNode`: kind 0, non-mapping root, missing key and non-sequence value all give nil. Correct.
- `configreg.go` language row: ID and rewrite are registered, with no run on an absent file. Correct.
- `languages.yaml`, `agentconfig/template.yaml`, `languageconfig/template.yaml`: valid values. Correct.
- `TestEnsure_StaleWalk` fixture: gives `golang-code, golang-testing, python-code` and both notice lines. Correct.

**Findings**

1. **MEDIUM, `design`**, `internal/languageconfig/reinterpret.go:71` (`skills.Content = kept`)
   - **Summary:** when every entry is dropped from a block-style list whose key line has a comment, the rewrite writes invalid YAML.
   - **Input:**
     ```yaml
     skills: # the hub's skills
       - scribe:golang-build
     ```
   - **Trace:** `kept` is empty, the sequence keeps its block style, and the comment sits on the key node. The yaml.v3 emitter then writes the comment first and `[]` after it (`emitterc.go:828-834`, with the empty-sequence branch at `:920-922`).
   - **Evidence:** the repository documents this fault at `internal/yamlengine/reconcile.go`, `liftEmptyValueComments`: "A key's line comment over an empty block collection marshals as invalid YAML."
   - **Consequence:** `applyReinterpretations` writes the bytes without re-parsing them, then writes the marker, so no later walk repairs the file. `languageconfig.Load` then refuses `language.yaml` for the hub's code roles.
   - **Reach:** needs a hand-written block list of build skills only. No local hub has one.
   - **Confidence:** PLAUSIBLE; traced in the emitter and backed by the repository's own comment, not reproduced.
   - **Fix:** when `kept` is empty, set the sequence to flow style and move the key's line comment onto it, as `liftEmptyValueComments` does.

2. **LOW, `design`**, `internal/languageconfig/reinterpret.go:52-61`
   - **Summary:** a comment attached to a dropped build entry or a dropped duplicate `-code` entry disappears, and the notice does not say so.
   - **Input:** `- scribe:golang-code # house rules` listed after `- scribe:golang-comments`. The first entry is kept, and the operator's note on the second is lost.
   - **Evidence:** comments live on the yaml node that the loop leaves out of `kept`.
   - **Fix:** for a duplicate, carry its comments to the kept entry when that one has none. A comment on a dropped build skill can go with it.

**Tool calls (2)**
- `internal/yamlengine/reconcile.go:295-350` and yaml.v3's `decode.go`, `yaml.go` and `emitterc.go`: my context lacked how yaml.v3 parses an empty document and emits an emptied list.
- yaml.v3's `emitterc.go` and `encode.go` on key line comments, plus a test and history search in `yamlengine`: needed to confirm finding 1's emission order.

I created no throwaway repository.
