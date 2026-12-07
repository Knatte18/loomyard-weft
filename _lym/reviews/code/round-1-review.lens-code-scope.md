```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: tracing each change in the diff to a goal point of the board entry and each goal point to the changes that build it.

**Goal points**

There is no plan and the record has no `Added after Discussion` entries, so the points come from the entry's `## What to do`:

- **G1.** Let `lym loom fmt` and `lym loom lint-comments` resolve the code worktree from a weft anchor.
- **G2.** Or state in the prompt which directory each verb runs from. This is the alternative to G1.
- **G3.** A refusal from these verbs could also name the directory to run from. This one is optional ("could").

**Per change**

- **C1** builds G1. `arm` picks `lymcwd.ResolveWithin` for `fmt` and `lint-comments` through `verbActsOnWorktreeFiles` (`internal/loomcli/arm.go:210-238`).
- **C2** is forced by C1. `arm` now sets `c.cwd` to the caller's cwd for these verbs (`arm.go:225-229`). C1 accepts a cwd below the anchor. Without C2, `planFormat` would resolve relative paths against `AnchorPath()`, which `wireLightweight` sets (`wiring.go:389`). That would break the help's existing claim that "A relative path resolves against the current directory" (`fmtverb.go:134`).
- **C3** builds G3 for `fmt`. The refusal's way forward now names `c.env.WorktreeRoot` (`fmtverb.go:158`).
- **C4** is forced by C1 and C3: help and docs saying where the verbs run from and that the refusal names the worktree.
  - `fmtverb.go:131-137`
  - `lintcomments.go:42-44`
  - `internal/loomcli/doc.go` hunk at 186
  - `docs/overview.md` hunk at 1550
- **C5** is forced by C1: rule and doc text describing `ResolveWithin`'s callers, which C1 makes stale.
  - The `lymcwd.ResolveWithin` doc comment (`lymcwd.go:159-163`)
  - `docs/shared-libs/lymcwd.md:89-92`
  - `docs/overview.md:89-90`
  - `pattern/PATTERN-cwd-resolution.md:8-11`
  - Whether loosening the rule is licensed is outside this lens.
- **C6** is forced by C1. `armAt`'s doc comment is narrowed to "Under the strict cwd gate…" (`arm.go:256-257`), and the error-passthrough comment in `arm` is reworded (`arm.go:217-218`).
- **C7** is forced by C1: the new test `TestArm_WorktreeFileVerbsFromTheRecordsSibling` (`armwithin_integration_test.go`). This includes commit `60c0810a1`, which only changes test setup.
- **C8** is forced by C3. `TestFmtCmd`'s `wantEnd` now expects the worktree path (`fmtverb_test.go:259`).

**Per goal point**

- **G1** is built by C1, with C2 and C4–C7 forced by it.
- **G2** is not built, and no change is needed: it is the stated alternative to G1, which the diff builds. The help texts (C4) also state where each verb runs from.
- **G3** is built for `fmt` by C3.
  - For `lint-comments`, the cwd refusal (`ErrCwdOutsideAnchor`, `anchor.go:151`) already names the anchored directory, and the lint-error path already names `c.env.WorktreeRoot` (`lintcomments.go:63`).
  - The findings envelope names no worktree (`lintcomments.go:67`). G3 is optional and the entry asks only about refusals, so this is no scope gap; whether it helps the agent belongs to the handler.
- The `lym creel post` refusal is listed under the entry's "What happened" but not under "What to do". The diff leaves it alone, which matches the entry.

**Findings**

None. Every change traces to G1 or G3, or is forced by a traced change. G1 is built, and G2 is satisfied by the choice of its alternative. No commit carries a `Pattern-Departure:` trailer, and none is needed for scope.

Tool calls: none. No throwaway repository created.
