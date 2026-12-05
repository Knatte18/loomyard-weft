```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed (F1, F2, F3, F5, F6, F7, F8, F9).

**Findings**

1. **MEDIUM**: the new section 5 rows for `MEMORY.md` and the parent-directory files, in `account-dir-trial-2026-12.md`.
   - The rows claim "Does a lym-started session load it: yes" on the evidence of a `stat` lookup. The parent-directory row says "yes; session 6 looked them up under the flags".
   - Section 4's session 6 table, in the same report, treats a lookup as no proof of loading: "the agent's `CLAUDE.md` | no; the file was looked up and not read".
   - The digest shows `stat ... ENOENT` for these files, so it proves the lookup only. Nothing was planted, so "yes" is an inference.
   - Proposed change: mark these cells "looked up; load not tried", as the report does for `rules/` and `keybindings.json`.
   - The F1 proposal said "yes" for these. Its premise is the lookup alone, so the "yes" in these cells contradicts the report's own lookup-versus-load rule.

2. **LOW**: the early `return` after "no measurement" in `session/main.go`, `runLauncher`.
   - A killed run now writes no digest. `run.sh` overwrites `data/session-<layout>.txt` with the "no measurement" output, but `data/session-<layout>-digest.tsv` stays from the earlier run.
   - A rerun that is killed therefore leaves a new report beside the old run's digest, and the pair looks consistent.
   - Proposed change: have the launcher or `run.sh` remove or rename the stale digest when no measurement was made. The fixer's own reading of "return without printing the digest" ignores this.

3. **LOW**: the `trap 'remove_login; exit 1' INT TERM` in `run.sh`.
   - A POSIX `sh` runs a trap only after the foreground command finishes.
   - A `TERM` sent to `run.sh` alone, not to the process group, runs the trap only after the session subshell ends. That is up to about 6 minutes of waits, and the login copy stays until then.
   - `INT` from a terminal reaches the whole process group, so it works.
   - The header's "removes ... when the session ends or is stopped" overstates the `TERM`-to-script-only case.

**No findings** for F2, F3, F5, F6 and F9. I checked the F6 comment, the F7 `backups` removal for the split layouts (`writtenRoot` is the state directory there) and the F8 `killed` prefix. The restricted role's early exit also reaches `kill()`, so F8 covers it.

**Tool calls:** none. My context already held every changed file.
**Throwaway repositories created:** none.
