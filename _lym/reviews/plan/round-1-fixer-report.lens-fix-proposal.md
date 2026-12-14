```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the reviewer's proposals the fix carried out.

**BLOCKING**: card 7 (`07-hubview-action-runner.md`, "D1's hold", the `watchServer` bullets). F17's "a returning `CheckBinary` means exit", combined with F18's "stop calling `Replaced` once it answered true", makes a second deploy during the closing wait end the server instead of re-exec'ing it.

- **Case:** the binary becomes B, `Replaced` sees it twice and answers true, and the server closes while an action runs. `Replaced` is no longer called. A second deploy makes the binary C. When the action ends, `check` answers exit and `CheckBinary` (`CheckWith` on the same watcher) runs.
- **Why it returns without exec:** `changedTwice` compares C with `previous`, which is B, so `seenTwice` is false and `CheckWith` returns (`internal/selfexec/selfexec.go:84-86` and `:128-131`).
- **Result:** the card ends the loop with `exitReplaced`. The next server comes from `lym view open` with a new token and no kept outcomes. That breaks D1's re-exec onto the new binary on the same port and token.
- **False claim in the card:** it says `CheckBinary` returns "on a failed exec or because the binary is the starting one again". A binary that changed again since `Replaced` last looked also makes it return.
- **Before the fix:** the plan did not exit here, so a later `CheckBinary` call would see C twice and exec.

No other findings.

Tool calls: none.
