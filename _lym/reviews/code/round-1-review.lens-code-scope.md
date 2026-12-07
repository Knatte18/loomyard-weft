```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points in the decision record.

**Decisions (the goal points under `## Goal`; the record has no `Added after Discussion` entries)**
- G1: have the shell guard refuse an interpreter run from a heredoc or an inline `-c` / `-e` argument whose script writes files, or state in the guard's documentation that this route is not covered.
- G2: check that a subagent's brief or settings carry the no-shell-edit rule.

**Per change**
- C1, the interpreter write match: the new `internal/shellguard/interpreter.go`, `shellEditPattern` extended in `rows.go:340`, the new steer text in `rows.go:103`, and the limits the row comment states in `rows.go:708-712` and `doc.go:38-43`. Traces to G1, which it builds by refusal, with the documented limits as the "not covered" half.
- C2, `internal/shuttleengine/claudeengine/testdata/settings-golden.json`: forced by C1, since the rendered pattern and steer change.
- C3, the 16 shell-edit rows added to `TestRows_PatternsDenyAndAllow` in `rows_integration_test.go:227-242`: forced by C1, as the test of the new match.
- C4, the publish row's code moved from `rows.go` into the new `publish.go`, and the ratchet entry for `internal/shellguard/rows.go` removed from `cmd/lym/filelength_test.go:55`: forced by C1.
  At the base `rows.go` was a ratchet-listed file at 1003 lines, so it "may only shrink" (`pattern/PATTERN-file-length.md:8`).
  C1 adds lines to it, so the file had to shrink, and a listed file that drops under the cap leaves the list (`PATTERN-file-length.md:10`).
  The commit message says this is why the code moved.

**Per decision**
- G1: built by C1, with C2 and C3 forced by it and C4 forced by the file-length rule.
- G2: no code change. It asks for a check, and the change description reports the result (`_lym/landing/summary.md`, "Subagents need no change to their brief…").
  The guard is a PreToolUse hook on every Bash call of the session, a subagent's calls included.
  Evidence the hook reaches a subagent: `docs/research/retro/retro-20261116-115411/refusals.jsonl:4` records a shell-edit refusal under `"kind":"fork"`.
  A check that changes nothing has no hunk to trace, so G2 has no unbuilt part.

**Findings**
None. Every change traces to G1 or is forced by a change that does, and both goal points are addressed.
Whether the edit-directive stencils (`contracts/stencils/engine/{claude,codex}/edit-directive.md:14`) should name the new route is a question of what the change leaves stale, so I left it to the affected-set lens.

Tool calls: none. Throwaway repositories created: none.
