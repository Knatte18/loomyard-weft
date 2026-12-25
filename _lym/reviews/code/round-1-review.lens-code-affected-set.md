```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**Affected set, per change**

1. `stencilstore.ChangedPins` now returns `[]ChangedPin`.
   - Callers: `internal/loomcli/stencilpins.go:47` and `internal/stencilcli/changed.go:68`. Covered.
   - Test: `internal/stencilstore/pins_test.go`. Covered.
   - Package and file docs: `internal/stencilstore/doc.go:26-27` covered. The header at `pins.go:1-2` is still true.
2. The parent notice is now counts plus `lym stencil changed <slug>`, and is sent only for a by-hand change.
   - Poster: `warnChangedStencils`, reached from `start.go:523` and `resume.go:76`. Covered.
   - Tests: both tables in `stencilpins_test.go`. Covered.
   - Docs: `internal/loomcli/doc.go:164-167`, the `stencilpins.go` header and the `startSuccessFields` doc. Covered.
   - A search of `contracts/`, `plugins/`, `PATTERN.md`, `pattern/` and the top-level docs finds no other text that quotes or describes the notice. There is no stencil to update.
3. The `stencils_changed` envelope field keeps its name, shape and content.
   - Readers: `resume_test.go:43-44`, `start` help at `start.go:556`, `loomcli/doc.go:165`. All still true.
   - The comments at `sharedbootstrap.go:151-152` and `stencilpins.go:19-21` are still true.
4. The new verb `lym stencil changed <slug>`.
   - Registration at `cli.go:207`, the group help and the `cli.go` header: covered.
   - `docs/overview.md:1814-1828`: covered.
   - The comment that lists which verbs run no specs pass, `cli.go:211-217`: **not covered** (finding 1).
   - The command-tree guards walk `newRoot()`, so they need no entry. The verb has an audience, `Use`, `Short` and `Long`.
   - `cmd/lym/main.go` lists modules, not verbs, so it needs no change.
5. The new import from `stencilcli` to `shedrun`.
   - The deviation list at `pattern/PATTERN-cli-cobra.md:67` is covered.
   - `stencilcli` is not in the refusal-way-forward entry's bound modules. The new refusals name a way forward anyway.
   - `PATTERN-cwd-resolution` names `NamedWorktree` for another worktree. `changed.go:57` uses `ResolveWorktree` on a worktree it has checked exists. Many production callers do the same with `fabricengine.WorktreePath`, such as `beamcli/target.go:58` and `loomcli/peers.go:301`, so I raise no violation.
6. Rubric items for this lens.
   - Stencil wording: no stencil changed.
   - Declared PATTERN changes: none declared. The one `pattern/` edit is forced by change 5.
   - Commit message: it matches the diff. The two `Loosened-Check:` trailers name the two tests whose assertion changed, each with a cause and a figure from the board entry. There is no `Pattern-Departure:` trailer, and none is needed.

**Findings**

1. **NIT, class `consistency`, `internal/stencilcli/cli.go:214`.** The comment on the kind labels says "validate, diff, and promote do not run a specs pass" and gives each verb's reason, but omits the new `changed` verb, which runs none either.
   - The diff updated the same statement in `docs/overview.md:1827-1828` ("the other verbs do not: a run's start records no spec for `changed` to compare"), so the two now disagree on the set.
   - Fix: add `changed` and its reason to the comment, or drop the verb list.
   - Evidence: `internal/stencilcli/cli.go:211-217`, `internal/stencilcli/changed.go:56-76`, `docs/overview.md:1827-1830`.

**Tool calls** (3; no throwaway repository created)

- Searched `contracts/`, `plugins/`, `PATTERN.md`, `pattern/`, docs and `cmd/` for the notice text, the pins record and the stencil verbs. My context held only a search over `.go` and `.md` files for some of those terms.
- Read the `startSuccessFields` span and searched for the "validate, diff, and promote" wording and the overview's notice mentions. No earlier search covered that wording.
- Searched the production callers of `ResolveWorktree` and `NamedWorktree`. My context had the rule but not how existing code applies it.
