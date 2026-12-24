```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the committed diff, read-only.

**Cases run**

I ran the push pattern with GNU grep 3.12 against real payload JSON. I built it in memory from the installed amend hook, replacing its `commit … --amend` tail with `push` plus the word end. That gives the same text as `gitSubcommandIn(scope, "push") + wordEndPattern` in all three scopes.

| Function or branch | Case | Result |
|---|---|---|
| `gitSubcommandIn(scope, "commit")` through `gitCommitCommandIn` | same concatenation as before | correct; the amend and llm-credit patterns are unchanged |
| `gitSubcommandIn(scope, "push")`, no flags | `git push`, `git push;`, `/usr/bin/git push`, `git push 2>&1 \| tail` | denied, correct |
| same, flag words | `-C "a b"`, `-C 'a b'`, `-C "$d"`, `-c a.b="c d"`, `--git-dir=x/.git`, `--no-pager`, `-p` | denied, correct |
| same, computed `-C $(pwd)` | `git -C $(pwd) push` | passes; the old publish pattern's word class also excluded the parenthesis, so no regression |
| same, subcommand boundary | `git stash push`, `git subtree push`, `git push-x`, `git log push`, `git -c push.default=x status` | pass, correct |
| same, flag value named push | `git -C push status` | falsely denied; the old pattern also did this, so no finding |
| `pushCommandPattern`, separators and scripts | after `&&`, a newline, `(`, `$(`; inside `bash -c "…"` and `sh -lc "cd x && …"` | denied, correct |
| `pushCommandPattern`, quoted mentions | `git commit -m "x; git push"`, a multi-line message, `grep 'git push' f`, `rg 'x\|git push'` | pass, correct |
| `pushCommandPattern`, escaped quote in a message | `git commit -m "say \"x; git push\""` | falsely denied; the row comment documents this misread |
| `pushCommandPattern`, documented passes | `GIT_TRACE=1`, `timeout 60`, `nohup`, `env A=1` | pass, as the row comment says |
| `pushCommandPattern`, heredoc message in `"$(cat <<'EOF' …)"` | push after `&&` and on the next line | denied, correct |
| `pushCommandPattern`, closed top-level heredoc | `git commit -F - <<'EOF'` … `EOF`, then `git push` on the next line | **passes, incorrect (finding 1)** |
| `pushRow` texts | forbidden characters in steer and notice | none, so `checkTexts` passes |
| `publishCommandIn` without the git alternative | `gh pr merge 3` | alternation still well formed; correct |
| publish and push rows together | spec with `DenyPublish`, no `AllowPush` (PR-Review, sampler) | push row installed as well; correct |
| `guardSwitchesOf` | zero spec; each field set | zero spec gives the push deny; every field maps to its own switch; correct |
| `shellSwitchInstalled` / `shellSwitchAnnounced` (Claude) | `allowPush` false, true | installed and announced; neither; correct |
| `switchInstalled` / `switchAnnounced` (Codex) | same | correct |
| `buildSettings` / `buildDenyNotice` signature change | zero value, `readOnly` | same branches as the old positional booleans; error returns untouched |
| `orchSpec` | fresh start and resume (`start.go:894`, `:911`) | both build through `orchSpec`, so both carry `AllowPush` |
| relaunch and crash resume | `relaunchSpec`, `resumeInterrupted`, the gate re-prompt | each copies the caller's spec whole, so the field survives; correct |
| `lym shuttle run` spec | any prompt | field set unconditionally; nothing it calls can fail on it |

**Findings**

1. **MEDIUM, design, `internal/shellguard/push.go:33` (`pushCommandPattern`)**
   - **Summary:** A `git push` on a line after a closed heredoc passes the guard. An agent that runs `git commit -F - <<'EOF'`, message, `EOF`, then `git push` in one call pushes with no secret check. This is a plain way to commit and push, not an evasion.
   - **Evidence:** My run printed `pass` for that command. It printed `DENY` for the same push on the heredoc operator's own line.
   - **Cause:** `topLevelReachPattern` (`internal/shellguard/rows.go`) counts a separator after a heredoc operator only on that operator's line.
   - **Existing remedy in the package:** `commitCommandPattern` (`internal/shellguard/llmcredit.go:49-51`) already closes this gap for commits. It adds `afterClosedHeredocsPattern()` (`internal/shellguard/heredoc.go:61`), `commandWordPrefixPattern` and the git pattern over `shellScopes[0]`.
   - **Undocumented:** The row comment at `push.go:16-20` lists what passes and does not name this case.
   - **Fix:** Add the same alternative to `pushCommandPattern`: `|(` + `afterClosedHeredocsPattern()` + `commandWordPrefixPattern` + `gitSubcommandIn(shellScopes[0], "push")` + `wordEndPattern` + `)`. Add one `push` row for the case to `TestRows_PatternsDenyAndAllow`. I have not checked that the longer pattern compiles and matches.

No other function or branch in the diff gave a wrong result, a swallowed error or an inconsistent state.

**Tool calls**

1. Read `rows.go:95-184`, `llmcredit.go` and the installed amend hook: the reach patterns and the heredoc handling were not in my context.
2. First pattern run: the shell guard refused it because of a heredoc-shaped test string, so nothing ran.
3. Read `heredoc.go` and the trace-record writers: `afterClosedHeredocsPattern` was not in my context.
4. Second pattern run: the shell's `grep` resolved to ugrep, which rejected the pattern, so I discarded the results.
5. Third pattern run with `/usr/bin/grep`: gave the results above.

I created no throwaway repository.
