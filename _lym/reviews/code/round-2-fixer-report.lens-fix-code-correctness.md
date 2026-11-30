```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F1 fix (commit `1c2351399`).

**MEDIUM: a snapshot taken after the dependency bound its handles carries no declaration head**
- **Changed text:** `AheadCreates` (`Declarations` filled from `c.Declarations`), the ahead branch in `renameDeclSource`, and the sentence in `loom-fragment-plan-ahead.md`: "You may rename a Go symbol that a snapshot plan creates under a `Create` target."
- **Problem:** `Declarations` is filled only while the snapshot's Create bullet is still `` `plan:x#Y` -> `head` ``. Once the dependency's batch is recorded, `BindHandles` calls `planparser.RewriteRefs` on its plan, and `rewriteBulletLine` collapses that bullet to a plain `` - `x#Y` `` (`internal/planparser/rewrite.go:117-125`, and the `IsHandleRef(oldRef) && !IsHandleRef(newOld)` / `singleRefLineRe` arms).
- **Concrete run:** the dependency has executed the card but is not merged. `takeSnapshots` / `writeSnapshot` (`internal/loomshed/aheadcheck.go`) copy its approved plan as the records branch holds it. `AheadCreates` still puts `x#Y` in `Refs`, but there is no declaration. A rename of `x#Y` finds the tree `not_found`, `Creates` true and `declared` false, so it gets blocking `rename-old-unresolved`.
- **What is wrong as a result:**
  - The stencil promises the rename is allowed, and the gate refuses it.
  - The detail blames "a C# member, or a symbol that plan only renames to", which is neither case.
  - The spec's "with a declaration head" stays true, but nothing says a head disappears once the dependency builds the card.
- **Not established:** I did not run this end to end, and did not check that the records branch commit holds the rewritten plan at the moment of a given snapshot. It rests on the plan living under `_lym` on that branch.
- **Test gap:** the new test rows only use an unbound `plan:` handle snapshot, so they cannot see this.

No other findings:
- `DeclarationOf` is nil-safe.
- `quarry.Name` does no I/O, so a unit the tree lacks is fine.
- The `named && renamed` guard falls back to the generic refusal.
- C# and parse-error inputs reach the new refusal detail.
- The unmerged rename row was shown to fail with the branch disabled.

Tool calls:
1. Grep over `rewrite.go`, `parse.go` and `aheadcheck*.go`: my context lacked how handle binding rewrites Create bullets and where snapshots are written.
2. `sed` of `rewrite.go` and `aheadcheck.go` spans: my context lacked the bullet collapse rule and the bodies of the snapshot writer.
