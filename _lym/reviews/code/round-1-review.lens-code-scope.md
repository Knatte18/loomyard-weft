```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points (lens code-scope).

**Decisions** (a decision record alone; it has no `Added after Discussion` entries)
- **G1**: the shell guard refuses a write, create or move to `<root>/_lym` or `<root>/.lym` when the root is not the anchor, and names the anchor path.
- **G2**: a commit on a task branch that adds such a path is refused before it lands, as a second guard.
- **G3**: extend the existing shell-guard and commit-guard tests with a subdirectory anchor; no new test file.
- **Rule**: nothing may exist at either root path. G1 and G2 carry it out.

**Change → decision**

| Change | Traces to |
|---|---|
| `shellguard/straylymdirs.go`, the `Rows` parameter and the row append | G1 |
| `shuttleengine/config.go` field and `withStrayLymDirs`, the `NewRunner` fill | G1 |
| claudeengine `settings.go` and `manifest.go`; codexengine `codexengine.go`, `guards.go` and `manifest.go` | G1 |
| `NewRunner` doc comment condensed in `run.go` | forced by G1 (line ratchet) |
| `Rows` callers in tests, the `//lym:seam` markers, the `allowedImports` entries | forced by G1 and G2 |
| `doc.go` edits in shellguard, claudeengine and landingshed | forced by G1 and G2 |
| `landingshed/straylymdirs.go`, two `changeStop` call sites in `finalize.go` | G2 |
| Halt on a changed path the parent already holds | none (F4) |
| Rows in `rows_integration_test.go`, `sampleStray` in `rows_test.go` | G3 |
| `TestFinalize_LymDirsOutsideTheAnchor` in `autorun_test.go` | G3; a new function in an existing file, so no new test file |

**Decision → changes**
- **G1**: built for absolute paths only (F1), and not for `git mv` (F2).
- **G2**: built as a check at Finalize, not as a refusal of the commit (F3).
- **G3**: built for the shell guard. The landing test stands in for a commit-guard test (F3).

**Findings**

**F1. MEDIUM, scope, `internal/shellguard/straylymdirs.go:53` (`strayLymDirsPattern`)**
- **Summary:** the shell guard lets through the relative spelling, which is how the goal describes the incident.
- **Goal evidence:** the writer carried the path as `_lym/landing/summary.md`, "and the next session, working from the repository root, wrote it there".
- **Code evidence:** the pattern matches only the absolute root directories, and its comment says "A relative path … pass". So `cd <root> && mkdir -p _lym/landing`, or `echo x > _lym/landing/summary.md` run at the root, is not refused.
- **The stated reason does not hold:** `_lym/landing/summary.md` says the guard "cannot know statically" the working directory. The Codex `PreToolUse` payload fixture at `internal/shuttleengine/codexengine/events_test.go:20` carries `"cwd":"/w"` beside the command. I did not confirm that field in a Claude `PreToolUse` payload.
- **Possible fix:** a pattern could match a relative `_lym` or `.lym` write when the payload's `cwd` is the root, and a `cd <root>` before one.

**F2. LOW, scope, `internal/shellguard/straylymdirs.go` (the `commands` alternation in `strayLymDirsPattern`)**
- **Summary:** G1 asks that a move be refused, but `git mv <src> <root>/_lym/x` passes.
- **Evidence:** the alternation lists `cp|mv|ln|install|rsync` in command position, so `mv` after `git` is never reached. The comment's list of what passes does not name it.

**F3. MEDIUM, decision, `internal/landingshed/straylymdirs.go:39` (`strayLymStop`)**
- **Summary:** G2 asks that "a commit on a task branch that adds a path" be refused. The diff refuses the landing of the net change instead.
- **The incident's commits pass both guards:** a path added in one commit and removed in a later one lands, which the test row `RemovedPathAtTheRootLands` pins. The goal describes exactly that sequence. A landing that does not squash carries the adding commit into the parent's history.
- **One route skips the check:** under pull request review, a pull request merged on GitHub ends PR-Review (`internal/landingshed/prreview.go:698` and `:866`). Finalize then finds the parent holding the work, and `strayLymStop` returns nil on `held`. The only callers of the check are `finalize.go:381` and `:688`.
- **In its favour:** "before it lands" can be read as the landing, and the change description states this choice openly. The run's parent should accept that reading or ask for a check at commit time.

**F4. LOW, scope, `internal/landingshed/straylymdirs.go:60-71`**
- **Summary:** G2 covers a commit that "adds a path", but the check also halts on a path the branch only modifies.
- **Evidence:** `ChangedPaths` is unfiltered (`internal/gitrepo/treereads.go:164` with an empty `DiffQuery`), and nothing tests whether the path exists at the base.
- **Effect:** in a repository that already tracks a root `_lym/x`, editing that file halts. The halt says "the change adds" it and tells the agent to `git rm` a file the parent owns.

**Tool calls**
1. Searched for `"cwd"` in the hook payload code and for `git mv` in shellguard. My context did not show whether the payload carries the working directory.
2. Searched the pull request code for the merged state and for callers of the new check. My context did not hold `prreview.go`.

I created no throwaway repository.
