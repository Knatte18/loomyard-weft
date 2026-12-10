```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 proposal the fixer carried out (the closed-area bound in `internal/gitexec/doc.go` and in the first bullet of `## Repository programs` in `pattern/PATTERN-gitrepo-client-boundary.md`).

The proposal mostly holds:
- **"Neither installed nor run."** The areaengine package doc says the area's confinement is Landlock through tenter, and reads go only to granted paths. `hostInputs` in `internal/areacli/geometry.go` lists `p.stateDir` only as a host input, with no grant. So lym's hooks directory is out of reach inside an area: the install cannot write the hook, and git cannot run it.
- **"The add or clone goes on."** `ActionHookInstall` is emitted by add (`internal/fabriccore/add.go:359`) and by clone (`internal/fabriccore/cloneflow.go:393`). `runHookInstall` logs a warning and returns nil, so both verbs go on.

Findings:

- LOW (unverified). Changed text: doc.go "Inside an area lym's post-checkout hook is therefore neither installed nor run." and the PATTERN bullet's matching line. The bound is true but incomplete: inside an area, git may also print a hint on each hook lookup.
  Evidence: git's `find_hook` calls `access(path, X_OK)`. On `EACCES` with `advice.ignoredHook` enabled, it prints "hint: The '&lt;path&gt;' hook was ignored because it's not set as executable." A Landlock denial on an ungranted path returns `EACCES`. grep finds no `ignoredHook` setting in `internal/gitexec`, so every hook-running git command inside an area may print that hint.
  Unverified: I could not run git under Landlock here, so the hint itself is not observed. If it shows, either the bound names the hint, or the confined spawn passes `-c advice.ignoredHook=false`.

I created no throwaway repositories.

Tool calls:
1. grep in `internal/areacli/geometry.go` and `internal/areaengine` for read-policy terms, and in `internal/fabriccore` for the hook-install action: to confirm add and clone both install the hook, which my context lacked.
2. grep in `internal/areaengine` for the confinement mechanism: to learn whether an area reads by grant only, which my context lacked.
3. grep in the areaengine package doc for its access model: to confirm reads are by grant only under Landlock.
4. grep in `internal/gitexec` for `ignoredHook`: to check whether lym already silences the advice that an `EACCES` on a hook path triggers.
