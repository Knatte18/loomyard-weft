```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Checked each set-premise finding by re-running its own search:
- **F5:** the four statements without committed evidence now carry a by-hand caveat at every site the search found. Those sites are `account-dir-trial-2026-12.md` lines 95, 99, 166, 266 and 354, and `summary.md` line 54.
- **F9:** the `environ` search finds one `/proc/<pid>/environ` statement, at report line 86, and it is corrected. The only other `environ` hits (report line 84, `summary.md` line 61) are the `TMUX` removal from the environment, which is unrelated.
- **F2:** nothing in the report, the earlier trial report, `README.md` or `summary.md` still says "works" about the design. The index entries at `README.md` line 315 and `landlock-trials-2026-12.md` line 9 hold no claim that it works.
- **F7:** the only places that name removal of the copied login are `run.sh`, the `main.go` header and `removeLogin`, and all three are updated. `grants/main.go` copies no login.
- **F6:** `grants/main.go` links `shared/plugins` under its own stand-in tree, not the operator's directory, so it needs no warning.

No throwaway repositories were created.

Tool calls:
1. Combined `grep` over `docs/research` and `summary.md` for the F5, F9, F2, F7 and F6 sets: to rerun each finding's own search, which my context did not hold.
2. `grep` for `account-dir-trial` in `README.md` and `landlock-trials-2026-12.md`: to check the index and outcome lines for claims that the design works.
