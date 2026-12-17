```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix change set (F2, F3, F4) agrees with its surroundings.

Sets left unchecked: none. F2 and F3 are sets and their searches were rerun; F4 is a single site.

- **LOW** — F2's "once" wording, two twins left as they were.
  - `internal/fabricengine/hostgit.go:111`: "HostGitCheck makes one check start of tenter under confinement from dir." The default, `checkHostGitStart`, goes through `CheckLine` and so through `runCheck`, which makes a refused start again after a replaced binary.
  - `internal/hubgeom/doc.go:15`: "that reader starts tenter once for a check each time it is called." That reader reaches `tenting.Confinement.Check` (`internal/shuttleengine/tenter.go:199`) and so the same retry.
  - `internal/hubgeom/coderun.go:15` says "makes a check start of tenter". It names no "once", so it is borderline and needs no change.

- **LOW** — F3, `pattern/PATTERN-tent-git-writes.md`, the shim line after the added sentence.
  - The line reads "A launch or revival at shim in a hub is refused for a missing or unapproved host git policy too."
  - It still names only missing or unapproved. The added sentence sits in the tented paragraph above it, and `CheckHostGit` gives the layer-missing refusal to any caller. I did not separately trace the shim start to `CheckHostGit`; the pattern line and `template.yaml` say shim needs the approved policy.

Tool calls:
1. grep for "once" / "one start" wording across `internal`, `pattern`, `docs`, `cmd` and `contracts`: my context held only the review's named sites.
2. grep for "missing or not approved" wording across the repository: needed the full set for F3.
3. `sed` of `hostgit.go` and `hubgeom/doc.go`, plus `git diff --stat`: those doc comments were not in context.
4. grep for check callers: needed to see whether the reader goes through the retry.
5. `cat coderun.go` and grep in `internal/tenting`: the reader's body was not in context.
6. grep in `shuttleengine` for the check function: needed to confirm the reader reaches `Confinement.Check`.
