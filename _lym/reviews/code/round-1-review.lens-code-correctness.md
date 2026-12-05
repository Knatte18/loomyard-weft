```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. For each function and branch the diff adds or changes, I ran one concrete case and checked the result.

**Cases run**

- `countCommitsOriginLacks`: correct in every case below.
  - When the first count is 0, it returns early with the old query. Correct.
  - When `ListRemote` fails, it returns the first count, as before. Correct.
  - For an annotated tag on origin, the peeled entry wins whichever order the two entries arrive in. Correct (`clone.go:353`).
  - The rewritten count walks HEAD, the branches and the tag tips that are left, and hides what origin advertises. Correct.
- `tagsOriginLacksByTree`: correct in every case below.
  - Origin has no tag of that name: the tag stays a tip. Correct.
  - Same name and same commit: the tag stays a tip and its commit is hidden. Correct.
  - Same name, different commit, same tree: the tag is dropped. Correct.
  - Different tree: the tag is kept. Correct.
  - The store lacks origin's commit: it is fetched into FETCH_HEAD. I checked this in a throwaway repository with an annotated tag rewritten on origin. `git fetch --quiet --no-tags --refmap= origin refs/tags/archive/a` exited 0, left every local ref unchanged, wrote FETCH_HEAD and brought the commit in. Correct.
  - The fetch fails: it logs a warning, `CommitTree` fails on the missing commit, `sameTree` returns false and the tag still counts as work. Correct.
  - `HasCommit` errors only when git cannot run, and that error reaches the caller. Correct.
  - A local tag that names no commit is skipped. Before the change it was a `--ignore-missing` tip of the walk anyway. Correct.
- `sameTree`: either read failing gives false. Correct.
- `oldLayoutHub`, `oldLayoutCause`, `oldLayoutWayForward`:
  - A hub with `_board` and no `_bolt` gets the cause and the clone. Correct.
  - A hub with no `_board` gets "". Correct.
  - A records layout that cannot be read gives the placeholder URLs. Correct.
- `hubReplacementClone`:
  - Two-repository, one-repository and `ErrRecordsLayout` hubs give the same text as the code before it was factored out. Correct.
  - `discardsWork=false` on the config path, so no `--discard-work` appears. Correct.
- `RefuseHubWithoutBolt`:
  - With `.git` present it returns nil. Correct.
  - A stat error other than absence is returned. Correct.
  - With `_board` present, the cause switches to the old layout and the work and discard text is kept. Correct.
- `ConfigDirs`: `NoBoard` is set only when Board is "". Correct.
- `missingBaseError`:
  - Board "" with `NoBoard` set: names the reason. Correct.
  - Board "" with no `NoBoard`: names the worktree reconcile, as before. Correct.
  - The hub-wide branch is untouched. Correct.
- `ReinterpretFlatProfiles`: correct in every case but the last.
  - An empty or comments-only file is returned unchanged. Correct.
  - A root that is not a mapping returns a decode error, which fails the walk as other reinterpretations' parse errors do. Correct.
  - A flat profile the template names is replaced and flagged. Correct.
  - A flat profile the template does not name is flagged and kept. Correct.
  - A profile reached through an alias, a merge key or a root merge, or one holding an anchor, is flagged and kept. Correct.
  - With nothing replaced, the bytes come back unchanged together with the flags. Correct.
  - The reconcile writes the marker after the first run, so the change runs once. Correct (`hubreconcile/reinterpret.go:62-88`).
  - **Not correct:** a mostly per-recipe profile with one module block set to null, for example `light: {darn: {darn: {writer: opus}}, loom: {loom: null}}`, is read as flat and replaced whole (finding 1).
- `flatProfile`:
  - A per-recipe profile gives false. Correct.
  - Flat `module: {key: scalar}` gives true. Correct.
  - Flat `module: {}` gives false. Harmless, since such a profile already loads.
  - A null or scalar at module depth inside a per-recipe profile gives true. This is finding 1.

**Findings**

1. **LOW, design.** Location: `internal/runprofile/reinterpret.go:596-613` (`flatProfile`), together with the replacement at `reinterpret.go:573-582`.
   - Summary: `flatProfile` calls a profile flat when any value at module depth is not a mapping. A per-recipe profile with a single null or scalar module block is therefore replaced whole by the template's profile of the same name. That drops every one of its valid recipe blocks, where only the one bad block needed a hand fix.
   - Evidence: `reinterpret.go:606-608` returns true on the first value that is not a map. `runprofile.go:261-264` (`decodeProfile`) refuses only that module, with "module %q must be a mapping of keys".
   - Mitigation: such a file already fails to load, and the replacement is flagged ("its old settings are dropped"). So the user is told, but the tuned recipes are not kept.
   - Fix: count a profile as flat only when no value at recipe depth is a mapping of mappings. Alternatively, flag and keep a profile that mixes both shapes, as the alias case does.

No other finding. The tag-tree rule, the FETCH_HEAD-only fetch, the surfacing of a failed fetch and the `NoBoard` branch each matched what they claim in the cases I ran.

**Tool calls**

1. Read `clone.go:126-162` and `700-712`, and `revwalk.go` (`CommitQuery`, `CountCommits`). My context held only diff hunks of these, not the unchanged middle of `hubReplacementClone`, the tail of the count query or how tips are rendered.
2. Built a throwaway repository at `.scratch/gitcheck-code-correctness` to check that `fetch --no-tags --refmap= origin refs/tags/<t>` writes FETCH_HEAD alone and brings in a rewritten annotated tag's commit. Git behaviour is not in the context.
3. `rm -r` of `.scratch/gitcheck-code-correctness`, the one throwaway repository I created. It is removed.
