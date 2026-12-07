```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fix carried out (lens fix-proposal).

no findings

I tried these cases against F1's condition, F2, F3, F5, F6, F7, F8's chmod-the-leaf option and F9, and none broke:
- **F1:** an area booted by an older binary gets no `XDG_STATE_HOME`. The constructors that launch sessions both read `LYM_STATE_HOME`.
- **F2:** the state home prefixes both the resume command and the fallback command. The PowerShell `WithEnv` form is never reached, since areas run only on Linux.
- **F8:** tightening every write grant's leaf to 0700, existing ones included, affects only directories of the same user inside the hub's area folder.

No tool calls made.
