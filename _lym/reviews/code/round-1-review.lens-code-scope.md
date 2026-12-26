```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal (lens code-scope).

**Decisions** (decision record alone; it has no `Added after Discussion` entries)
- G1: let `lym quarry move` accept a destination under the worktree's `.scratch` link, or give it a way to delete a span. The two are alternatives, so one is enough.

**Changes to decisions**
1. `openDestinationDir`, and `moveLines` using its directory and name (`internal/quarrycli/move.go:113-159`, `184-200`): builds G1, first alternative.
2. `sameFile` taking two roots, and its lexical `filepath.Clean` shortcut removed (`move.go:204-217`): forced by 1. Names in two different roots cannot be compared as text, and the `Stat` comparison covers the same-name case.
3. `replaceFile` parameter renamed from `repo` to `dir`, with its doc comment (`move.go:219-268`): forced by 1, since the directory is no longer always the repository.
4. Scratch link path resolved in `PersistentPreRunE` and passed to `newMoveCmd` (`internal/quarrycli/cli.go:24`, `69-85`): forced by 1.
   - The standalone branch (`anchor := cwd`) goes slightly past the hub case. The verb already runs in that mode and the goal says "the worktree's `.scratch` link", so it is not separate scope.
5. `ScratchLinkPath` taking an anchor path (`internal/fabricengine/scratchlink.go:62-65`) and its caller (`internal/loomcli/darnwiring.go:238`): forced by 4, because `loc` is nil in standalone mode. The context's search shows no other caller.
6. Help text (`move.go:55-56`) and `docs/overview.md:1829`: forced by 1, as they describe the changed behaviour.
7. Table row `SpanToNewFileUnderScratchLink` and its `scratch` field (`internal/quarrycli/verbs_test.go`): forced by 1, as its test.

**Decisions to changes**
- G1: built by 1, with 2-7 forced by it. The span-delete alternative is not built and is not required.

**Findings:** none. No change is unrequested, and no goal point is left unbuilt.

**Tool calls:** none. No throwaway repository was created.
