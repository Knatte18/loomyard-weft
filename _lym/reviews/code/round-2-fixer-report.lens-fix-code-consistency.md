```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency self-check of the F1 docs edit (`docs/gate-farm.md`, the four lines added after the keeper-log sentence).

Unchecked finding sets: none. F1 is the only finding, and it names one site.

No findings.

- The new lines agree with the registration in `internal/gatecli/farmssh.go`, which uses `-LogonType S4U` with `-Force`, so a later setup run does replace a stored-password principal.
- They agree with the change description (`_lym/landing/summary.md:53`), which says the principal would need a stored password if `wsl.exe` does not start under S4U.
- `docs/overview.md` mentions the task only for the rerun case and has no twin of the reboot troubleshooting text.
- The doc comments, `rem` lines and `Ready` line keep the boot claim, as the ruling asks.

Tool calls:
- One `grep` over `docs`, `internal`, `README.md` and the change description for the keeper log, the task name and the reboot wording. My context did not show every sibling mention.
