```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the fixer's change set.

**Sets left unchecked:** none for F1, F2, F7 and F8. F3, F4, F5, F6 and F9 name a single site or code pair, so I ran no separate set search for them.

**Findings**

1. **MEDIUM**: F1's change to the batch key has a twin that was left unchanged, `internal/gatecli/doc.go:260-261`.
   - It says "Under `--gate batch` only tier0, and a listed tier that covers it, run that scope. Each other listed tier runs the cards' packages alone".
   - The code now uses the lowest declared tier of the hub's language, not tier0. `scope.go`, the `cli.go` help and `template.yaml` were updated to say so.
   - In a hub whose tier0 is of another language, this package doc states the opposite of what runs.

2. **MEDIUM**: F2's new red-first behaviour is missing from `internal/gatecli/redfirstdoc.go:40-41`.
   - It says "When neither the worktree root nor any tier's `dir` holds it, the build steps of the tiers that fit the kind run first", and nothing about any other case.
   - `ensurePackages` now also runs a tier's own build when another directory does hold packages. `python-hub.md` and `typescript-hub.md` were updated to say so.

3. **LOW**: `docs/dotnet-hub.md:374` still says "What calls still save is the one build per call and the `--no-build` test runs".
   - This is the same guide F7 fixed at line 100 to "each distinct step once".

4. **LOW**: `docs/dotnet-hub.md:181` still says "so the hub's `gate.build` runs once after a removal, with no test".
   - A tier with its own build also checks the removal (`internal/gateslot/doc.go:184`, "Like `gate.build`, it also builds a red-first checkout and checks a removal of unused imports").
   - The fix did not cause this, but it is a sibling of F7's "one build" wording in the same file.

Outside my lens: `doc.go:256` and `scope.go:295` say `--main-packages` adds "tier0's module", while the code uses `hubModuleTier`. This predates the fix.

I created no throwaway repositories.

**Tool calls (6)**
1. Grep of docs and code for one-build wording; my context lacked the repo-wide search (F7, F8).
2. Grep for tier0 wording; my context only had the reviewer-time subset (F1).
3. Grep for red-first build and "nothing to run" wording; not in context (F2, F8, F9).
4. Grep of the `gatecli` and `gateslot` package docs for batch, vet and red-first text; those files were not in context.
5. Grep for batch-key and build wording across docs and `languages.md`; not in context.
6. Read the matching lines of `redfirstdoc.go`, `doc.go` and `dotnet-hub.md`; only single grep lines or nothing were in context.
