```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's two proposals (F14, F15) as carried out in the plan change set.

**LOW. `RealPath` now reads as applying to `Prefix`** (07-gitshim-reading.md, Inputs, `Repo(at RepoAt)`; 08-gitshim-run.md, `realLookups`)
- **Changed text:** card 7 says "`RealPath` applied to each path it gives", listing `CommonDir`, `Toplevel` and `Prefix`. Card 8 says "`RealPath` is applied to non-empty values only."
- **Problem:** `Prefix` is relative to the toplevel, while `RealPath` is `filepath.EvalSymlinks` with a cleaned-path fallback. It would resolve `Prefix` against the shim process's working directory, which under `-C` is not the toplevel.
- **Concrete case:** if that directory holds a symlink with the same name as `Prefix`, the rewrite `path.Join(Prefix, p)` points the pathspec at the link's target, and the wrong file is staged.
- **Fix:** in both cards, name `CommonDir` and `Toplevel` as the only values `RealPath` applies to.

I found no other case where either proposal is wrong or breaks a sibling:
- **F14:** the header skip holds with an unresolved or moved state root. The new `TestRealGit_SkipsEveryShimDirectory` rows depend on the header, not the root.
- **F15:** a code store `.git` directory yields the common dir with an empty `Toplevel`, so forwarded calls are refused. Card 7's table refusals, such as `update-ref`, do not depend on `Toplevel`. A bare repository yields an empty `CommonDir` and passes.

Tool calls: none. No repositories created.
