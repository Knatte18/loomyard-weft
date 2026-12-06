```yaml
lens: fix-proposal
outcome: reported
```

no findings

Cases I built against each proposal:
- **F1:** with the lock guard broken, the third start fetches and installs over the stub. The test then fails on the installed-bytes assertion, which matches the fixer's red-check. With the guard intact, `flock -n` from a second process on the held `lymfarm.lock` fails, so the fetch is skipped. The stub's probe prints the version and the script execs it, which exits 0, so the exit-0 assertion holds.
- **F2:**
  - Probe status 1 with no installed or previous server falls through to the "neither ... passes" stop.
  - Probe status 2 with none stops with `machine_exit`.
  - A failed `mv` after the installed server moved to `previous` still leaves the previous server to run.
  - `stop` exits, and the EXIT trap removes `$partial`.
- **F3:** the two `#` header lines are harmless in the rendered script. A repo-wide grep (excluding `_lym`, `.lym` and `.git`) for the old header wording matched only the new line at `pair.go:711`.
- **F4:** comment-only change.

Tool calls: one grep for the old header wording elsewhere in the repo; my context did not show callers or tests that might pin it.
