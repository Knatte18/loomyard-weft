```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F1–F6 fix. Did its sets cover every member?

Unchecked findings: none among the set-shaped ones (F1–F4). F5 and F6 are single-site, so there was no set to search.

no findings

- **F1:** the way-forward text and its expected strings all carry the new wording. `docs/python-hub.md:190` still agrees with it.
- **F2:** the remaining "whatever `beam.gate_host` says" hits (`docs/gate-farm.md:259`, `internal/gatecli/farmdoc.go:153`) are about upkeep calls, not the unread-toolchain line.
- **F3:** the searched files hold no other claim that all of the hub's tier runs stay local.
- **F4:** every caller that passes a non-empty build command to `UnreadToolchainCause` or `ToolchainCause` goes through `buildCommandLine`. `internal/gatecli/farm.go:227` passes `""`, which the review rejected as a finding.

Tool calls, none of which my context already covered:
1. Searched `internal`, `docs` and the other source directories for the `.venv` / `uv python install` wording, to find F1 sites in files not yet read.
2. Searched `internal` and `docs` for "whatever …" claims, to rerun F2's set against the changed tree.
3. Searched the farm code and docs for "stays on this machine" / "provisions none" wording, to rerun F3's set.
4. Searched `internal` for build-command and cause-function callers, to rerun F4's set.
