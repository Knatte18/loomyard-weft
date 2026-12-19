```yaml
lens: fix-code-correctness
outcome: reported
```

Task: checked the correctness of the F1 change (`` `echo SURVI$()VED` `` and its comment in `internal/reedcli/smoke_selvage_keepalive_test.go`).

no findings

- **bash:** the full line prints `SURVIVED`, and the typed text does not contain that word. The tails `()VED` and `)VED` are syntax errors that return to the primary prompt, and `VED` and `$()VED` are not-found commands, so no tail swallows the next copy.
- **The `echo `-only loss:** this leaves `SURVI$()VED`, whose not-found message contains `SURVIVED`. The shell still answered after Ctrl-C, and the old `SURVI""VED` line behaved the same way.
- **Delivery:** `sendKeysLine` uses `send-keys -l` with no intermediate shell, so `$()` reaches the pane as typed.
- **pwsh on Windows:** nothing here ran it. From PowerShell's parsing rules, `SURVI$()VED` as an argument should expand to `SURVIVED`, and the tails should be parse errors rather than continuations. The fixer-report should call this unverified.

No tool calls made, and no throwaway repository created.
