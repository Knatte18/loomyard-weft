```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens and found no findings: everything outside the changed lines that reads or asserts a changed item is either covered by the diff or still correct as it stands.

**Per change, the affected set and whether it is covered**

1. **The three Bolt git grants are dropped from `internal/tenting/agentpolicy/grants.yaml`.**
   - Tenter's copy, `cli/testdata/lym-agent/grants.yaml` at the pinned pseudo-version: covered. Its non-comment lines match lym's copy, so `TestAgentPolicy_MatchesTenterLymAgentTestData` holds.
   - `TestAgentPolicy_GrantsNoWriteOnEitherStore`: covered. It adds `PlaceholderBoltGitCommonDir`, whose definition is at `internal/tenting/tenting.go:90-92`.
   - The hub test `TestAgentPolicy_ATaskSessionWritesItsIndexAndNoRefOfEitherStore`: covered. It now runs `update-ref` in the records sibling too.
   - The policy header and the comments on `bolt-git-common-dir` (`grants.yaml:11-12,144-145`): covered. The bullet saying a session can reach every ref and object of Bolt's common dir is removed.
   - The pattern background's grants section, its own-records-commits section and its board-writes section: covered.
   - `docs/overview.md`, the other `pattern/*.md` files and the stencil packages hold no claim that the records store stays writable, and none names a `bolt-git-*` grant. Not affected.

2. **`codeStoreWriteDirs` becomes `storeWriteDirs`, and `tentGuards` adds Bolt's objects, refs and logs to the git writes.**
   - Callers in `internal/shuttleengine/tenter.go`: lines 153, 528 and 646 call the guard functions, and line 212 uses `guard.gitWrites`. The refusal text at `tenter.go:214` still holds: it says the approved policy is older than the shipped one, which grants no such write, and names `OutdatedAgentPolicyWayForward()`. No wording change is forced.
   - The `gatecli` `codeRunConfinement` (`internal/gatecli/tenting.go:41`) is a separate function with the same name, so it is not affected.
   - Tests:
     - `TestRunner_StartsSessionsInTenter`'s `wantGuarded` now includes the store's objects, refs and logs.
     - `TestTentReach` gains the `linkedBolt` row.
     - The `codeRunConfinement` tests in `tenter_test.go` (lines 436 and 864) pass a Bolt directory but assert no guarded-path list, so the new paths do not affect them.
   - Docs: covered. The comments on `tentGuard.gitWrites` and on `tentGuards` (`tenterreach.go`), and `internal/shuttleengine/doc.go:89-90`, all name the records store's directories.

3. **Two test renames.** `TestAgentPolicy_GrantsNoWriteOnTheCodeStore` becomes `…OnEitherStore`, and `…NoRefOfTheCodeStore` becomes `…NoRefOfEitherStore`.
   - The Held-by lines in `pattern/PATTERN-tent-git-writes.md` are updated.
   - The handler's leftover grep, run before this fork, found no reference to either old name anywhere in the repository.

4. **The `PATTERN-tent-git-writes` entry and its background.**
   - The `PATTERN.md` entry now says "either store's objects, refs or logs". The background's intro, grants, start-check, own-records-commits and board-writes sections agree with the code: the grants are gone and the guard probes both stores.
   - This round's constraints section declares no PATTERN changes, so "Declared PATTERN changes landed" raises nothing.

5. **Commit messages.** No commit in the range carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. None is needed for the affected set: no test assertion was loosened. The only departure from the record, the pseudo-version pin instead of a tagged release, belongs to the scope lens and the handler.

**Findings**

None.

**Tool calls**

1. A grep across `.go`, `.md` and `.yaml` files for statements that the records store stays writable or has write grants: the manifest held no repository-wide search of that wording.
2. A grep for callers of `tentGuards`, `outsideTentGuards`, `codeRunConfinement` and `gitWrites`, and for users of the Bolt placeholder: the manifest held the definitions but not their callers.
3. Read of `tenter.go:195-235` and a grep of the placeholder doc in `tenting.go` and of `doc.go`: the refusal text that consumes `gitWrites` was not in context.
4. A grep of the other `pattern/` files and of `docs/` for records-store write claims: the manifest held only `PATTERN-tent-git-writes.md`.
5. A grep for claims that only the code store is read-only, and for the old grant names, in `docs`, `pattern`, `internal` and `cmd`: to find any doc the diff left stale.
6. A stencil and `docs/overview.md` search, run twice because the first regex exceeded ugrep's complexity limit: stencil wording was not in context. Neither run found any match.

I created no throwaway repository.
