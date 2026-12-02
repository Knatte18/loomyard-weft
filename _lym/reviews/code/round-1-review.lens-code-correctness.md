```yaml
lens: code-correctness
outcome: reported
```

code-correctness lens: each function and branch the diff adds or changes, the case I ran through it, and whether it holds.

**What I ran**
- **`agentconfig.RenameBoardPolicySkill`**
  - Empty or nil input: the count is 0, so the bytes come back unchanged. Correct.
  - A skill list or button line naming `ly:board-policy`: the name is replaced and the count reported. Correct.
  - A skill named `ly:board-policy-extra` (or anything with `ly:board-policy` as a prefix): it becomes `board-policy-extra`. The plain substring match also renames names it was not meant for (NIT, below).
- **`fabricengine.AddTemplateExcludePaths`**
  - Empty bytes: the node is not a document, so the input comes back unchanged. Correct.
  - A file with no `warp_exclude`: unchanged. Correct.
  - `warp_exclude` as a sequence: unchanged, and the strict load refuses it anyway. Correct.
  - A list holding every template path: unchanged. Correct.
  - `warp_exclude: CLAUDE.local.md mine.txt`: the missing paths are appended and the file re-encoded. Correct.
  - A template that fails to parse: the error is returned and the reconcile wraps it in a FileError. Correct.
  - Encoder failure: the error is returned and no marker is written. Correct.
  - `warp_exclude:` with no value, or `warp_exclude: ~`: this is a null scalar node with an empty value. The paths are written into its Value but its Tag stays `!!null`, and the rewritten file then fails to load. **Wrong** (MEDIUM finding, below).
- **`heddleengine.renderedByHeddle`**
  - The rendered skill file (frontmatter, then `\n\n`, then Marker): the closing fence matches `\n---\n` and the leading newline is trimmed, so it returns true. Correct.
  - A plain file that opens with Marker: true. Correct.
  - An unmarked file with frontmatter (`---\nname: board-policy\n---\n\nmine\n`): false. Correct.
  - Frontmatter that never closes: falls through to the Marker prefix check, false. Correct.
- **`heddleengine.skillFrontmatter` and the skill branch of `fileText`**
  - The board-policy row: produces frontmatter, then Marker, then the shipped heading, the policy, the repository heading and the hub rules.
  - The description is unquoted YAML with no `: ` or leading indicator, so it parses as before. Correct.
- **`Render` writing the skill target into a fresh anchor**
  - `writeRendered` creates the parent directories (`render.go:227-231`). Correct.
  - The `!held` removal branch cannot fire for this target while the shipped entry exists, and Ordered ignores a blank override. Correct.
- **`heddleengine.withMarkdownEntries`**
  - A duplicate slug, whether between a markdown entry and shipped.json or between two markdown entries: detected, because each entry is appended before the next is checked. Correct.
  - Package init order: `shippedStore` depends on `targetTable` through `ValidateEntry`, and Go orders initialisation by those references. Correct.
- **`placeReach`**
  - A skill target that is not a JSON object: the skill case is reached. Correct.
- **`codexengine.skillPath` and `projectSkillPath`**
  - `board-policy` with the anchor holding the file: returns the path. Correct.
  - The same name with an empty anchor, or the file absent: returns "". Correct.
  - `board-policy` where the path is a directory: `IsRegular` is false, so "". Correct.
  - `:x` and `x:`: "". Correct.
  - `ly:board-policy`: the plugin lookup finds nothing, so "". Correct.
- **`codexengine.skillFileTail`**
  - `board-policy`: `skills/board-policy/SKILL.md`. Correct.
  - `ly:board`: `skills/board/SKILL.md`. Correct.
- **Codex callers**
  - `Prepare` passes the symlink-resolved `workDir`; `SkillLoadMessage` and `ClassifySkillLoad` pass the unresolved `c.dirs.Anchor`.
  - Both name the same file, and classification matches on the tail or on the printed content, so it holds whichever spelling the model read. Correct.

**Findings**

1. **MEDIUM, design:** `internal/fabricengine/reinterpret.go:265-282`
   - **Summary:** a hub `fabric.yaml` holding `warp_exclude:` with no value, or `~`, is rewritten into a file that no longer loads.
   - **Why:** the null scalar passes the `ScalarNode` check and gets the template paths as its Value, but keeps `Tag: !!null`. yaml.v3's encoder keeps a tag that differs from the value's resolved tag, so it writes `warp_exclude: !!null CLAUDE.local.md …`. Decoding that fails ("cannot decode !!str as a !!null"). Fabric loads strictly, so every fabric load on the hub is refused, and the marker means the reinterpretation never runs again to repair it.
   - **Evidence:** `reinterpret.go:265` checks only `list.Kind`, and `:282` assigns only `list.Value`. This rests on my reading of yaml.v3's encoder and resolver; I did not run it.
   - **Fix:** set `list.Tag = "!!str"` alongside the Value (or reset `Tag` and `Style`), and add a test row for `warp_exclude:\n`.
2. **NIT, design:** `internal/agentconfig/reinterpret.go:87-91`
   - **Summary:** the rename is a raw substring replace, so any name that starts with `ly:board-policy`, such as an operator's `ly:board-policy-x`, is renamed too.
   - **Fix:** match the name only when it is not followed by a name character (letters, digits, `-`).

No throwaway repositories created.

Tool calls:
1. `heddleengine/render.go:95-200`, `fabricengine/warpexclude.go` and `claudeengine/skillload.go:20-110`: my context lacked the `Render` write and exclude branches, how exclude lines are seeded, and Claude's skill-load classification.
2. `heddleengine/render.go` `writeRendered`: to check that a render creates the nested `.claude/skills/board-policy/` directory.
