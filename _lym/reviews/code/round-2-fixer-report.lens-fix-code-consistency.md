```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency lens over the F9/F10 change set (ecbbd60cf).

Findings left with an unchecked set: none (I reran the searches for both F9 and F10).

1. MEDIUM: `internal/shuttleengine/doc.go`, probe paragraph. The inserted sentences break the antecedent of "The error names each such path and the grants file to change."
Evidence: that line now directly follows "A grant on one plugin's install directory or on `hooks/pre-commit` is such a grant." So "each such path" reads as the paths that are not detected. The caveat belongs after the "The error names" sentence, or that sentence needs to name the refused paths.

2. LOW: sibling statements of the refusal condition still say only "could write", while a launch is now also refused for a path behind a replaceable link.
Sites: `internal/shuttleengine/tenter.go:2`, `:57`, `:95`; `tentingrestart.go:54`, `:87`, `:152`; `internal/orchengine/doc.go:262`.
`tenter.go:95` ("A path the session could write is an error") documents the function whose error text this fix changed. That error also still opens with "policy lets it write %s" for a link-only hit.

3. LOW: `internal/tenting/tenting.go`, `probeScript` walk. A relative guarded path used to be judged against the start directory (`*) t=.`). The new walk starts at `t=/`, so a relative path is now looked up under `/` and goes unreported, which fails open.
The docs now state that the paths are absolute, and `engine.go:63` says the same of `Launch.GuardedPaths`. Nothing enforces it for a config directory taken from `CLAUDE_CONFIG_DIR`: `claudeConfigDir` (`claudeengine/scope.go:174`) returns the variable as is, and `usersetup.go:100` joins `plugins` onto it. This needs a relative `CLAUDE_CONFIG_DIR`, which is unusual. I did not check whether the numbered-account launch path can carry one.

Tool calls (no throwaway repositories created):
- grep for probe and writability wording across the repo: sibling comments and docs were not in context.
- grep for `GuardedPaths` and the `Check` callers: caller set and path contracts were not in context.
- grep for the sources of the account config directory: needed to test the new "absolute paths" claim.
- `sed -n` of `resolveConfigDir`, `claudeConfigDir` and `launchConfigDir`: function bodies were not in context.
