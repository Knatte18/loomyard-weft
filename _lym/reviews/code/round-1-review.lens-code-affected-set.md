```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, covering what the diff forces outside the lines it touches.

**Affected set per change**

1. **New row `llm-credit` (SwitchNone) in `Rows()`**
   - **Claude install and notice:** covered. `shellSwitchInstalled` and `shellSwitchAnnounced` both know SwitchNone, and `renderShellGuard` handles several patterns.
   - **Codex install and notice:** covered through `switchInstalled`, `switchAnnounced`, `guardCommand` and `denyNotice`. The orch gets it too, because no launch input lifts a SwitchNone row.
   - **Claude hook counts:** covered. `settings_test.go` moves 14→15 in the toggle matrix, and 14→15 and 12→13 in the `Prepare` cases. It also gains an "exactly one" assertion for the row. I found no other hard-coded row count under `internal` or `cmd`.
   - **Tests that derive their rows from `shellguard.Rows`:** covered with no edit needed. These are codexengine `guards_test`, `manifest_test`, `prepare_test` and `command_test`, claudeengine `manifest_test`, and the `shuttleparity` seats and producers tests.
   - **`rows_test.go` text rules:** covered by loops over every row (forbidden characters, whole-command clause, no Claude tool named on Codex, single edit and gate notices). The new texts satisfy them.
   - **`cmd/lym/norecoverydeny_test.go`:** it reads `Forms`. The row has none, which is right for a pattern-shaped deny.
   - **`testdata/settings-golden.json`:** the new row is absent. No Go file names the fixture. It was stale before this diff, since the base's `lym quarry move` edit rule is absent too. The change description discloses this. Not a finding.
   - **Codex argument size:** all PreToolUse entries travel in one `-c` argument, which `execve` caps at 128 KiB, and no check guards that setting. The Bash guards total about 61 KB as TOML-escaped text in this session's settings, rendered by the installed lym with 15 rows. I did not measure the new row. Rows of its kind run 3–16 KB, so the argument stays well below the cap. Not a finding.

2. **`gitCommitCommandIn` extracted from `amendCommandPattern`**
   - Its two callers are the amend row and the new row. The amend concatenation yields the same string as before. Covered.
   - The `amend.go` file header is left stale: F1.

3. **`afterClosedHeredocsPattern` extracted from the shell-edit row**
   - Its callers are `inPlaceEditAfterClosedHeredocPattern` and `commitCommandPattern`. The shell-edit string is unchanged. The `heredoc.go` header still fits. Covered.

4. **`doc.go`**
   - It describes the reading past closed heredocs, the limit on `shell -c` there, and the row itself. This matches the code, which uses `shellScopes[0]` only. Covered.

5. **Docs and rule documents**
   - `docs/overview.md:474` and `:927` name only conditional rows, so an always-installed row makes neither stale.
   - `PATTERN-shell-guard-table`, `PATTERN-leaf-packages` (no new import beyond stdlib) and `PATTERN-engine-parity` still hold.
   - `PATTERN-refusal-way-forward` holds. The steer's way forward, the same commit without the line, is a step the agent may take. Its background list of pattern-shaped denies already omitted other rows, such as `hub-tmux-server` and `publish`.
   - `PATTERN-file-length` holds: `rows.go` is 960 lines.
   - The directive declares no PATTERN changes.

6. **Shipped stencils, specs and skills**
   - No text under `contracts` or `plugins` tells an agent to add such a line. `loom-final-summary-spec.md:26` and `:56` forbid it. The change description reports this outcome. No stencil is changed.

7. **Commit messages**
   - `628c5d364` carries a `Root-Cause:` trailer in its last paragraph, and it names a gap the diff closes.
   - No test limit is loosened. The raised counts are exact values forced by the new row.
   - No departure trailer is needed.

**Findings**

**F1. Severity NIT, class consistency. Location: `internal/shellguard/amend.go:1`**
- **Summary:** the file header still says the file "holds the steer, notice and pattern of the amend deny", but the file now also holds `gitCommitCommandIn`, the shared `git commit` matcher that the LLM credit row uses.
- **Evidence:** `internal/shellguard/amend.go:1` and the `gitCommitCommandIn` definition in that file; its second user is `commitCommandPattern` in `internal/shellguard/llmcredit.go`.
- **Fix:** extend the header to say the file also holds the pattern matching a `git commit` command, without naming the other row.

I found no other member of the set left wrong.

**Tool calls (5 of 6 used, no throwaway repository created)**
1. Golden-file content and history, and the commit that added `amend.go`: context lacked how stale the fixture was and what the amend row's own change had touched.
2. The rest of `rows_test.go`, plus the row-name uses and Claude hook-command tests: the earlier output was truncated.
3. Docs, `pattern/` and stencil mentions of the guard rows, and size limits: context held only partial grep hits.
4. Remaining PreToolUse tests and fixtures outside claudeengine: the earlier search was cut at 50 lines.
5. `hookSettings` and `maxArgumentBytes` in codexengine: context lacked how the rows reach the Codex command line.

Correction to the count: there was a sixth call, which measured the rendered guard sizes with `jq`, because no source states them. That makes 6 of 6 used.
