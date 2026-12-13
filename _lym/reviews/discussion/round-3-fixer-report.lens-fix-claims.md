```yaml
lens: fix-claims
outcome: reported
```

fix-claims: I checked whether the facts and bounds the fix added or rewrote hold against the code at HEAD and against git 2.53.0.

**MEDIUM: D10 `merge-in`, "replaces each conflicted path's index entry with its stages from merge-tree's conflicted file info through `git update-index --index-info`".** As written, the mechanism leaves an index that is wrong.
In a throwaway repository on git 2.53.0 I wrote the result tree with `read-tree -m -u HEAD <tree>` and then piped merge-tree's info lines (`100644 <oid> 1\tf`, and the same for stages 2 and 3) into `update-index --index-info`. The stage-0 entry stayed: `ls-files -s` listed stage 0 beside stages 1, 2 and 3 for `f`.
The info lines add the stages; they do not replace the entry. The design must first remove the stage-0 entry, for example with a mode-0 line for the path, or build the index from the stages alone.
The fix's other two claims held in the same run: the result tree holds the conflict markers, and the info is in the `<mode> <object> <stage>\t<path>` form that `--index-info` reads.

**MEDIUM: support log Turn 4, "both are reached only from the `lym fabric` verbs D10 already decides".** The code disproves this.
- `ExpireOriginArchiveTags` in `housekeeping.go` is called from `internal/beamcli/dobbyprime.go:207`, a beam verb.
- `housekeepStores` is called from the teardown runner, `internal/fabricengine/runners.go:671`.
- `ResetPairCode` in `destroy.go:2852` is reached from `lym webster reset`.

The webster and teardown paths are decided elsewhere: D10 covers webster, and Turn 4 lists pair teardown as refusing in a tent. Even so, the sentence's "only from the `lym fabric` verbs" is false, and the dobby prime path is not decided anywhere.

Other changed claims I checked and found to hold:
- `lym-host` sits beside lym's state directory. `standalonestate.UserStateDir` joins `<base>/lym` (`internal/standalonestate/standalonestate.go:189`).
- A hard reset removes `SQUASH_MSG`; I observed this on git 2.53.0.
- Master's strand is `<shortname>:<slug>:webster`, from `MerriamStrandRole` in `roles.go`.
- `runCheckedEnv` passes its variables to `gitexec.RunWithEnv`, whose child drops only `GIT_DIR`, `GIT_WORK_TREE` and `GIT_OPTIONAL_LOCKS`.
- `PlanReset` refuses a target that is not an ancestor of HEAD.
- The tenter README refuses a grants file missing its `env` or `network` section, and documents the `Config directory` link rule.

Throwaway repository created and removed: `.scratch/gitcheck-fix-claims`.

Tool calls:
1. A git run in the throwaway repository, because how merge-tree, `update-index --index-info` and reset behave was not in my context.
2. Grep of the `housekeeping.go` functions and of `standalonestate`, because their callers and the state-dir layout were not in my context.
3. Grep of the callers of the housekeeping and destroy entry points, to test the support log's "reached only from" claim.
