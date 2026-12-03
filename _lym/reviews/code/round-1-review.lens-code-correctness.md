```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff's changed functions and branches. I found nothing wrong.

**Per function or branch: the case I ran, and whether it is correct**

- **`claudeDenies` Agent row, the rendered hook command** (`internal/shuttleengine/claudeengine/settings.go:352-358`), run under `sh` with the command taken from the HEAD golden:
  - `{"tool_input":{...,"isolation":"worktree"}}` prints the deny JSON and exits 0. Correct.
  - `"isolation": "worktree"`, with a space after the colon, is denied and exits 0. Correct.
  - A prompt quoting `\"isolation\":\"worktree\"` prints nothing and exits 0. Correct: inside a JSON string every `"` is escaped, so the pattern's closing quote after `isolation` can only match the real key.
  - `"isolation":"none"` prints nothing and exits 0. Correct.
  - Empty stdin: `grep` finds no match, the `&&` chain stops, `; true` makes it exit 0, and it prints nothing. Correct.
- **`steerAgentWorktreeDeny` against the `init` forbidden-character check** (`settings.go:35`, init loop at `settings.go:654+`): the steer holds no quote or backslash, so the deny JSON inside `echo '…'` stays well formed. The golden's rendered command shows it intact. Correct.
- **`buildSettings` deny loop with `installed` always true** (`settings.go:580-586`): every one of the golden's 16 input combinations carries exactly one Agent entry. Correct.
- **The settings golden** (`testdata/settings-golden.json`): I decoded the old and new JSON and dropped the isolation Agent entry from each new document. What remains equals the base exactly. Correct: the golden changes only by the new entry.
- **`guardCandidates`** (`claudeengine/manifest.go:295-303`): the steer maps to `agent-worktree-deny` and `Engine` is set to `engineName`, so `MissingItems` skips the item (`shuttleengine/manifest.go:156`) and the Codex comparison never asks for it. The other Claude denies keep an empty Engine and are still compared. Correct.
- **`madeForClaudeSubagent`** (`internal/battencli/leftoverpairs.go:31-33`), traced by hand:
  - `/hub/prime/.claude/worktrees/agent-1` is skipped. Correct.
  - The same path with a trailing slash is skipped, since `Clean` strips the slash. Correct.
  - `/hub/x.claude/worktrees/a` is not skipped, because the match needs a separator before `.claude`. Correct: it matches on path segments.
  - `…/.claude/worktrees/agent-1/sub` is not skipped (not directly under). Correct for where Claude Code puts its worktrees.
  - An empty path is not skipped: `Clean` gives `.`, and so does `Dir`. Correct.
  - Windows `C:/…/.claude/worktrees/a`: `Clean` turns the slashes into `\`, and `claudeAgentWorktreesDir` is built with `filepath.Join`, so the two compare equal. Correct.
  - The path source is `dotgit.Worktree.Path`, which `stripDotGit` turns into the worktree root (`internal/dotgit/worktrees.go:105,135`). So `Dir` is the parent directory, as the predicate assumes. Correct.
- **The `dobbyOrphans` skip branch** (`leftoverpairs.go:66`): a skipped worktree never reaches `ResolveWorktree`, `pairs` or `standing`. A stray review-pair entry with its slug is then dropped as not standing, which matches its no-pair status. No error path changes. Correct.
- **The `config.go` way-forward text change**: it changes only a string constant, and no code path depends on it. Correct.

**Findings:** none.

Tool calls:
1. `grep` over `internal/dotgit` for the worktree `Path` source, because my context lacked how `dotgit` builds `Path` (this call's `jq` failed on a typo). It also printed a diff, which didn't count.
2. The golden-delta check by `jq`, the Agent-entry count per combination, and the rendered Agent hook run under `sh` on five payloads. My context held the golden only as truncated diff lines and had never run the hook.

I created no throwaway repository.
