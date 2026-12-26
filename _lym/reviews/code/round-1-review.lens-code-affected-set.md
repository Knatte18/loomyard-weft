```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens on the diff `6556d529..HEAD`.

**List: per change, the set found**

1. `fabricengine.ScratchLinkPath` now takes an anchor path.
   - The callers are `internal/loomcli/darnwiring.go:238` and `internal/quarrycli/cli.go:77`. Both pass `AnchorPath()`, or the cwd in standalone mode. Covered.
   - `internal/loomcli/historyfamily_pairhub_test.go:195` asserts `<AnchorPath>/.scratch`. The value is unchanged, so it still holds.
   - The unexported `scratchLinkPath(l, slug)` and its users are unaffected.
2. The signatures of `newMoveCmd`, `moveLines`, `sameFile` and `replaceFile` change.
   - All callers are in `internal/quarrycli/cli.go:85` and `move.go`. Covered.
3. `quarrycli` now imports `fabricengine` and `fslink`.
   - `PATTERN-leaf-packages` does not name `quarrycli`, and many other CLI packages import `fabricengine`.
   - `PATTERN-cli-cobra.md:62` lists `quarrycli` among the packages calling others with no engine of their own. That is still true.
   - `docs/overview.md:1833` names its imports to explain that there is no `quarryengine`. That point still holds.
   - `PATTERN-lym-files` allows links only through `fslink`. Production code creates none, and test files are not scanned. Covered.
4. `lym quarry move` accepts a destination under the `.scratch` link.
   - **Help:** updated at `move.go:55`. It is incomplete for an anchored worktree, see finding 1.
   - **Group help:** `cli.go:35` is still true.
   - **`docs/overview.md:1829`:** updated.
   - **Edit directives:** the `claude` and `codex` `edit-directive.md` stencils defer to `lym quarry move --help` for the argument forms. They need no change of their own.
   - **`internal/editdirective/doc.go:12` and the shellguard rule texts and row:** they name no destination limit, so they are still true.
   - **Tests:** the existing rows of `TestCommand_Move_RewritesFiles` stay valid, including `DestinationOutsideRepositoryRefused`. One row was added.
5. Answer fields and output shape are unchanged. `to` still reports the destination as given, without any `:line` suffix.
6. Declared PATTERN changes: none declared, none in the diff.
7. Commit message: the `Root-Cause:` trailer names the defect the diff removes. There is no `Pattern-Departure:` trailer, and no figure or agreement claim.

**Findings**

1. LOW, consistency, `internal/quarrycli/move.go:55`
   - **Summary:** the help does not say that, in a worktree anchored at a subdirectory, the scratch destination must be spelled `<anchor>/.scratch/...`.
   - **Why it matters:** the shipped edit directive tells agents that scratch files go "under `.scratch/` in the working directory", and sends them to this help for the argument forms. An agent at the anchor who types `.scratch/x.go` gets a path relative to the worktree root. `openDestinationDir` finds it is not under the link, and `MkdirAll` creates a plain `.scratch/` at the worktree root. The link's exclude line is `/<anchor>/.scratch`, so that file is not covered by it and can be committed by mistake, which is the harm the issue describes.
   - **Evidence:** `internal/quarrycli/move.go:52-56` and `:184-199`; `internal/quarrycli/cli.go:71-77`; `contracts/stencils/engine/claude/edit-directive.md:15,21`; `docs/overview.md:235-236`.
   - **Not run:** I read this from the code and did not drive it in an anchored hub.

**Tool calls**

1. A grep over `.scratch` literals, `fabricengine` importers, guard tests and docs naming `quarrycli`, plus `docs/overview.md:1800-1840`. My context held only the callers of the symbol and the matches for "quarry move", not the import guards or the surrounding overview text.
2. A grep of the pattern files for `fabricengine` rules and of the stencils for `.scratch`. The pattern output in my context was truncated, and the `.scratch` wording of the shipped stencils was not in it.

I created no throwaway repositories.
