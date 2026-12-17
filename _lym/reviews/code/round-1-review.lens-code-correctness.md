```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness review of the diff's changed functions, branches and error paths.

**List: what I ran**

I rebuilt the row's top-level pattern from the Go constants, with root `/r` and anchor `/r/app`. I ran it under GNU grep 3.12 on JSON payloads. The rebuild leaves out the two `shell -c` scopes, so I did not run those.

`strayLymDirsPattern`
- `mv /a/s /r/_lym/s`, `cp … >/dev/null`, `mv … && ls`, `mkdir -p /r/_lym/{a,b}`, `dd of=`, `cat > … <<EOF`, `&> /r/.lym/x`: denied, correct.
- `rm -r /r/_lym`, `cat /r/_lym/x | tee /tmp/y`, `dd if=/r/_lym/x of=/tmp/y`, and an unquoted move out: allowed, correct.
- A move or copy out whose destination is quoted: denied, **incorrect** (C1).
- `cp`/`mv` in with a trailing `2>/dev/null`, `2>&1` or `# note`: allowed, **incorrect** (C2).
- `cp /a/s "/r/_lym/my file"`: allowed, **incorrect** (C2).
- `mv -vt /r/_lym a` and `git mv app/s /r/_lym/s`: allowed, **incorrect** (C3).
- `touch -r /r/_lym/x /tmp/y` and `ln -s /r/_lym/x`: denied although neither writes there. These are rare, so I raise no finding.

`strayLymDirsRow` and `Rows`
- Zero stray: no row, correct.
- Ordinary root: steer and notice correct.
- Root holding a `'`: **incorrect** (C4).

`withStrayLymDirs` and `NewRunner`
- Equal paths, or paths differing only by a trailing slash: no root set, correct.
- Empty or uncontained anchor: a root is set, but `toldErr` refuses every public method first, correct.
- `NewBrokeredRunner` goes through `NewRunner`, correct.

Engine pass-through (Claude `standingDeniesFor`, `guardCandidates`, notice; Codex `guardInputs`, `launchFacts`)
- Zero and set stray: the same value reaches the hooks, the notice and the manifest, correct.

`strayLymStop`
- Nil seam, empty anchor, or anchor equal to root: returns nil, correct. `landingDeps` wires every seam it reads.
- `TaskHead`, `BranchPoint` or `ChangedPaths` fails: wrapped error, so the driver re-steps, correct.
- Empty path list, `src/app/_lym/x`, or a bare `_lym` symlink or gitlink: nil, nil and halt, correct.
- Path deleted at the head: Lstat answers not-exist and it is skipped, correct.
- Lstat fails otherwise: error, correct.
- `parentHoldsWork` errors or answers true: halt and nil, as the autorun check does, correct.

`changeStop` at both call sites
- Halt before the queue join: no entry is written, correct.
- Halt under the lock: `keepOutOfBatches` marks the entry failed, correct.
- Fixer commits: the loop, or the check after `mergeAndGate`, checks them again, correct.
- Batch member: its own check ran before it joined, and `atEntryHead` pins the head, correct.

**Findings**

**C1 — MEDIUM, design** — `internal/shellguard/straylymdirs.go:81`
- Summary: the `destination` pattern accepts an opening quote or backslash after the whitespace as the command's end. A move or copy out with a quoted destination is therefore denied.
- Denied in my run: `mv "/r/_lym/s" "/r/app/_lym/s"`, the same with single quotes, `mv /r/_lym/s "/r/app/_lym/s"`, and `cp /r/_lym/s "$HOME/x"`.
- This blocks the recovery the row means to allow. It contradicts the function comment ("A remove, and a move or copy out of such a directory, pass") and `internal/shellguard/doc.go:123`.
- Evidence: the tail `[[:space:]]*([;&|()<>` + "`" + `"']|\\|$)` at `straylymdirs.go:81`. The only move-out test row is unquoted (`rows_integration_test.go`, `move_out_to_the_anchor`).

**C2 — MEDIUM, design** — `internal/shellguard/straylymdirs.go:81`
- Summary: ordinary copies and moves into the directory pass when anything but a separator or a bare `>` follows the destination, or when the quoted destination holds a space.
- Allowed in my run: `cp /a/s /r/_lym/s 2>/dev/null`, `… 2>&1`, `… # note`, and `cp /a/s "/r/_lym/my file"`.
- The comment's list of what passes names none of these.
- Evidence: `straylymdirs.go:79-81`, and the comment at `straylymdirs.go:55-67`.

**C3 — LOW, design** — `internal/shellguard/straylymdirs.go:85-88`
- Summary: `git mv <src> <root>/_lym/…` and a clustered target flag (`mv -vt <root>/_lym a`) pass, and the comment's list of what passes does not name them. `git mv` is a plain move into the directory.
- Evidence: the command alternation at `straylymdirs.go:85-88`.

**C4 — LOW, design** — `internal/shellguard/straylymdirs.go:38-41`
- Summary: the steer and notice now hold run-time paths that nothing checks for forbidden characters.
- Claude's hook puts the steer raw inside `echo '…'`. A worktree path with a `'` leaves the hook command with an unbalanced quote, so it is a shell syntax error on every Bash call. A `"` or `\` breaks the deny JSON.
- `checkTexts` runs only at package load, over the zero `StrayLymDirs`.
- I did not run a hook with such a path.
- Evidence: `internal/shuttleengine/claudeengine/settings.go:460` and `:311-316`; `internal/shellguard/rows.go:934-937`.

**Tool calls**
1. Ran the rebuilt pattern: my context held the constants but no result. The session's `grep` is ugrep, which failed on complexity, so this run gave nothing usable.
2. Read `renderShellGuard`, `denyJSON` and Codex's `guardCommand`: my context lacked how the steer is quoted into the hook.
3. Reran the pattern with `/usr/bin/grep`, because of the failure in call 1.

I created no throwaway repository.
