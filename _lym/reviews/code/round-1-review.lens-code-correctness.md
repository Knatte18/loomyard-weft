```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff to `internal/reedcli/smoke_selvage_keepalive_test.go`.

**Each branch, the case I ran, correct or not**

1. **Survival retype loop (lines 169–179), first key discarded.** Bash runs `cho SURVI""VED` and prints `cho: command not found`, which does not contain `SURVIVED`. The 2s window runs out and the line is typed again. The second `echo` prints `SURVIVED` and the loop breaks. **Correct.**
2. **Retype loop, late answer.** Bash answers the first line after more than 2s, so two or more copies are queued. The first `SURVIVED` breaks the loop, and the leftover lines are `echo` builtins that fork nothing. They leave the `before` snapshot and the later `sleep 300` launch alone, since bash reads lines in order. **Correct.**
3. **Retype loop, discarded first line that starts a forking command-not-found handler** (`cho` going to the rc file's `command_not_found_handle`). The retyped `echo` runs only after the handler exits, so the handler is gone before `SURVIVED` shows. **Correct.**
4. **Retype loop, Enter dropped.** The next copy is appended to the same readline line: `echo SURVI""VEDecho SURVI""VED`. That prints `SURVIVEDecho SURVIVED`, and the loop passes. **Correct.**
5. **Retype loop, a discarded prefix that ends between the two quote characters** (`echo SURVI"` lost). Bash reads `"VED⏎`, which leaves a double quote open, and shows its continuation prompt. Every retyped `echo SURVI""VED` holds two quotes, so the quote never closes. No `SURVIVED` ever appears, and the test fails at the deadline even though the shell survived. The failure is informative, since the capture shows the `&gt;` prompts, but it is a false failure. **Not correct** (finding 1).
6. **Retype loop, deadline boundary.** The deadline is checked only after a full `paneEventuallyContains` wait of about 2–3s. So the "within 10s" in the failure message can mean about 12s. Every call's error goes to `t.Fatalf` on the subtest's own `t`. **Correct**; the overshoot is too small to raise.
7. **`jobOwnsForeground` on POSIX, before the fork's child has exec'd.** The child bash has already called `setpgid` and `tcsetpgrp`, so tmux's `#{pane_current_command}` reads the foreground group leader's name, `bash`. That differs from `sleep`, so it returns false. **Correct.**
8. **`jobOwnsForeground` on POSIX, after exec.** The leader's name is `sleep`. `jobCommand`, which is `strings.Fields("sleep 300")[0]`, is also `sleep`, so it returns true. This guarantees the second Ctrl-C reaches the exec'd `sleep`. **Correct.**
9. **`jobOwnsForeground` when `display-message` fails.** `t.Fatalf` runs inside the closure. The closure captures the subtest's `t` and is called on the subtest's goroutine. **Correct.**
10. **`jobOwnsForeground` on Windows.** It returns true at once, so the loop does what the old loop did: it takes any new descendant. **Correct, and unchanged.**
11. **PID collection once the job owns the foreground.** The new PIDs are the `sleep` PID, which is the forked child's PID kept through exec, plus any short-lived prompt-hook child. `pollProcessGone` waits out such a child, which exits by itself. **Correct.**
12. **Second Ctrl-C followed by `pollProcessGone`.** The SIGINT reaches the foreground group, which is `sleep`, and `sleep` dies. **Correct.**

**Findings**

1. **LOW · design · `internal/reedcli/smoke_selvage_keepalive_test.go:171`**
   - **Summary:** The retype loop can never recover from a discarded prefix that ends between the two `"` of `echo SURVI""VED`. Bash is left inside an open double quote. Each retyped line adds two quotes, so the quote never closes, and the subtest fails at 10s with Selvage alive. That is a flake path left inside the fix.
   - **Evidence:**
     - Line 171 types the line `echo SURVI""VED` on every pass.
     - Lines 167–168 say a key typed while the shell handles the Ctrl-C can be discarded, which covers more than the first key.
     - `sendKeysLine` (`internal/reedcli/smoke_test.go:688-696`) types the text with `send-keys -l` and sends Enter as a second, separate tmux command.
   - **Fix:** Use a typed form in which no discarded prefix can leave the shell waiting for more input, such as `echo SURVI\VED`. Cutting before or after the backslash runs a bare `VED`, which fails harmlessly. Update the comment at line 166, which says the quotes keep the typed text from containing the output.

Tool calls: none. No throwaway repository was created.
