```yaml
lens: fix-consistency
outcome: reported
```

Task: checked the change set (F1–F5 commit, F7 commit, `_lym/landing/summary.md` edits) for agreement with its surroundings.

no findings

- The removed `kdekit.Opener` has no remaining reference in the searched code, docs, patterns or records. The package doc, `docs/overview.md` and the change description all agree with its move into the test.
- The new `allowedTmuxkitOutsideTmuxTier` entry matches the admission `PATTERN-test-speed` gives a `tier1` file that uses only the `/proc` probes. The tier purity test passed in the parent's gate run.
- The change description's new statements (`SessionOf`, the per-window pids, the wait for the hub to empty, `Blast radius: windows`) match the code, and the description validator passed.

Tool calls (1 of 6):
- One grep over `_lym` (excluding `reviews`), `docs`, `pattern` and `internal/kwinplace/doc.go` for `Opener`, `Blast radius` and `allowedTmuxkit`. My context had searched only for `kdekit` outside `_lym`.
