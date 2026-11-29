```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the F1–F4 fixes cover every member of each finding's set.

Unchecked findings: none of the set-shaped ones (F1 and F3 searched; F2 and F4 each name one site). F5 was out of the fixer's scope.

1. **MEDIUM: F3's set is only partly covered.**
   - **Changed text:** the `runAtLowPriority` wiring in `green.go` `expandPackages` and `prebuild.go`.
   - **Summary:** a test run's other `go list` processes still start at nice 0, through bare `exec.CommandContext`.
   - **Evidence:**
     - `internal/impactset/derive.go:60`, `internal/impactset/guards.go:136` and `internal/impactset/mains.go:32` each run `go list` over `./...`; two of them add `-tags tier0,tier1,tier2,tier3`.
     - The gate calls them at `internal/gatecli/scope.go:303` (`DeriveTargets`), `:345` (`DependentPackages`) and `:242` (`ModuleMainPackages`). I did not read which of these functions reaches `guards.go:136`.
     - F3's premise is that go processes run as part of a gate run keep normal priority because only the shells were lowered. The review named only the two sites it had found.
     - The new text in `doc.go` ("the `go list` that expands a tier's package pattern") and in `_lym/landing/summary.md` is accurate as narrowly worded. Neither states that the scoper's `go list` runs keep normal priority.
   - **Possible dispositions:** lower these runs too, or state them as a bound in `doc.go`. They are short next to the prebuild.

F1: the "interactive program wins" claim is gone from `child_unix.go`, `doc.go` and `summary.md`. It remains in the `child_windows.go` `newShellChild` doc, where cgroups don't apply, so I raise no finding. F4 and F2: no further members.

Tool calls:
- grep for subprocess starts in `gatecli` and the packages it uses: my context lacked `impactset`'s and the other packages' exec sites.
- grep for priority claim sites across the repo and `summary.md`: my context lacked any repo-wide view of those claims.
- grep for `impactset` calls from `gatecli`: my context did not show whether a gate run reaches those `go list` sites.
