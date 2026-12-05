```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun the set-premise searches for F3 (sites saying the farm installs packages) and F8 (sites saying the server keeps a lower hard core limit), and check the fix covers every member.

**F3: no findings.** The grep for "farm installs …" wording found no remaining stale site. The four named sites are reworded, and `internal/langtable/langtable.go:211`, `internal/farmserve/doc.go:184`, `internal/farmserve/provision.go:293` and `docs/gate-farm.md:176` already say the setup script installs the packages.

**F8: LOW.** `internal/gaterun/child_unix.go:28` still reads "The farm server does so to set both limits to 1, or, under a hard limit below 1, to that limit." After the fix only the test-only mode keeps a hard limit below 1. A production server under one exits at startup. The fix reworded `cmd/lymfarm/main.go` and `internal/farmserve/sandbox_linux.go` but left this twin comment. Its first clause, "does so to set both limits to 1", may still hold, since the server raises the limit when it may. The "under a hard limit below 1" clause is the part that is now wrong for production.

Unchecked: F1, F2 and F7 premises are single-site, so I ran no set search. F4 and F6 are single-site too. I did not search for other `Probes` constructors; the fixer's own grep found only `DefaultProbes`.

Tool calls (2, no throwaway repository created):
1. `grep` for "farm installs / failed to install" wording across `.go` and `.md`. Context lacked a repo-wide search of this wording.
2. `grep` for "lower hard limit", `LimitCoreDumps` and `ulimit -c` across `.go` and `.md`. Context lacked a repo-wide search of this wording.
