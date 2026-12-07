```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. For each function or branch the diff adds or changes, I ran a concrete case step by step.

**Cases run:**
- `arm`, verb `fmt`, cwd at the records sibling root: correct. `ResolveWithin` sees the `-weft` suffix and resolves to the owner `Location`. `armAt` wires with the anchor path, then `arm` sets `c.cwd` to the sibling directory. An absolute code path passes `strictlyInside(WorktreeRoot)`.
- `arm`, verb `fmt`, cwd in a subdirectory of the sibling: correct. `gitWorktreeRoot` climbs to the sibling root, which takes the same path as above.
- `arm`, verb `fmt` or `lint-comments`, cwd below a subpath anchor in the code worktree: correct. `checkCwdWithinAnchor` resolves symlinks on both sides through `normalizePath`.
- `arm`, cwd in the code worktree above a subpath anchor: correct. It refuses with `ErrCwdOutsideAnchor`, naming the anchored directory.
- `arm`, `armAt` fails after `wireLightweight` (for example `loadRouting` errors): correct. `c.cwd` keeps the anchor path, and the pre-run aborts with no verb run.
- `arm`, any other verb: unchanged. It still goes through `Resolve`, and `c.cwd` comes from the wiring.
- `arm` under a production binary on a closed-area hub, run by a process outside that area: **wrong** (finding 1).
- `verbActsOnWorktreeFiles` with `fmt`, `lint-comments`, `status` and an empty name: correct, giving true, true, false, false. The review groups are skipped before `arm`.
- `planFormat` with the new `cwd`, relative `a.go` typed from the sibling: correct as the docs state it. It joins to `sibling/a.go`, which refuses as "no such file" or "outside this worktree" and writes nothing.
- `planFormat` with a relative path through a sibling symlink into the code worktree: correct. `EvalSymlinks` lands inside the root and the file is accepted.
- `fmtCmd` refusal with `WorktreeRoot` set: correct. The way forward carries the root through `%s`.
- `lintCommentsCmd` from the sibling: correct. It lints the owner's `WorktreeRoot` against the owner's `ConfigDirs`.
- `resolvePersistentPreRun` for `fmt` or `lint-comments` from below the anchor or a sibling subdirectory: **wrong** in part (finding 2).

**Findings:**

1. **BLOCKING, design.** Location: `internal/loomcli/arm.go:211-215`.
   Moving `fmt` and `lint-comments` from `lymcwd.Resolve` to `lymcwd.ResolveWithin` drops the closed-area hub guard for both verbs.
   - `cmd/lym/main.go:294` installs `areacli.GuardPath` through `lymcwd.InstallHubGuard` for every non-exempt command.
   - Only `resolveCore` calls it (`internal/lymcwd/lymcwd.go:140-144`), and `ResolveWithin` (`:168-188`) never does.
   - The pre-run's own `Resolve` would hit the guard, but it discards the error (`internal/loomcli/cli.go:299`).

   So a lym process outside an area hub's area can now run `lym loom fmt`, which rewrites files, and `lint-comments`, which reads files and runs git, on that hub's worktree with no area refusal. Before this diff, `Resolve` refused it.
2. **LOW, design.** Location: `internal/loomcli/cli.go:297-301`.
   For a cwd below the anchor or in a sibling subdirectory, the pre-run's strict `Resolve` fails, so `hubgeom.ReconcileBeforeLoad` is skipped. `arm` then accepts the cwd, and `lint-comments` loads the gate config (`internal/loomcli/roundgate.go:26`) without the post-binary-change reconcile. The comment at `cli.go:298` ("A cwd that does not resolve is left to the verb's own resolve, which refuses it") is now false for these two verbs.

**Tool calls:**
1. Grepped for `InstallHubGuard` and `hubGuard` installers, and `normalizePath` and `checkCwdAnchorGate`. Context lacked who installs the guard and how the anchor checks normalize symlinks.
2. Read `cmd/lym/main.go:280-305` and `areacli.GuardPath`. Context lacked the production install condition and what the guard refuses.

I created no throwaway repositories.
