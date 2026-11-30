```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fix change set agrees with its surroundings.

1. **LOW**: `internal/dobbyengine/reinterpret.go`, the F1 change to `retiredFlag`; its twin was left as it was.
   - The lookup and load refusals at `internal/dobbyengine/config.go:235` and `:255` still say `fix it with \`lym config beam --set <key>=…\` in that worktree`, even when `where` is the local file. That command writes the worktree layer, which the local value still overrides.
   - This is the same defect F1 fixed, and a local `unattended` reaches line 235 or 255 through `LookupWithSource`.
   - The text predates this fix, and the review did not name it.

2. **LOW**: `internal/hubreconcile/walk.go` and `reinterpret.go` (`carryAutonomyFull`), set beside `ReinterpretAutonomyFull`.
   - On the first machine on the new build, one walk mails two contradicting notices. The reinterpretation flags a non-prime local `unattended` ("beam.yaml stops loading there; way forward: run …"), then `carryAutonomyFull` rewrites that same file.
   - The prime's local value and the worktrees' own files are also flagged twice, because `CarryAutonomyFull` ends with the same `flagRetiredValues` pass.
   - Neither `hubreconcile/doc.go` nor `_lym/landing/summary.md` says the first notice is superseded.

3. **LOW**: `internal/hubreconcile/doc.go`, the new paragraph "Another per-machine step …".
   - It comes before the paragraph about the first per-machine step, so "Another" has nothing before it to refer to.
   - It defines its marker and skip rule as "those of the step below". Moving it after that paragraph fixes both.

The `orch-role.md` and `role-autonomy.md` trigger changes agree with each other. I found no other description of the per-machine carry that went stale.

Tool calls:
- grep for per-machine and "not rewritten" wording across `.go` and `.md` files: my context did not show sibling descriptions outside the edited packages.
- grep for other `lym config beam --set` ways forward: my context did not include `config.go`, `reedcli` or `landingshed`.
