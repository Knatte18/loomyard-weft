```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the round-1 change set.

**Sets left unchecked:** F2 (callers of the code-run confinement). I ran no search for it, because the new sentence names the group ("every confined code run, such as a gate tier") rather than listing members.

**No findings.**
- **F1, F3 and F5:** the reruns found no remaining text that places tenter on PATH or as a separate install, apart from `docs/research/llm-code-run-unconfined.md:116`. That is a dated study pinned to an older commit, so it records that state.
- **"No tenter to run" and "tenter found":** the remaining uses, in `template.yaml`'s code-run clause, `tenter.go`, `claudecli`, `gatecli` and the webster stencil, are still true of the code.
- **F4:** `docs/overview.md:759` and `pattern/PATTERN-cli-cobra.md:50` agree with the new dispatch comment.

No throwaway repository created.

Tool calls:
1. `git grep` for standalone, PATH and installed-tenter wording: the review named only some sites.
2. `git grep` for "no tenter" sentences with an `_lym` exclusion: failed on the pathspec and returned nothing.
3. `git grep` for dispatch-ordering claims: my context lacked any other statements of it.
4. `git grep` for "no tenter" sentences again, without the exclusion: replaces call 2.
5. `git grep` for fixture strings and installed-tenter wording: needed to rerun F5's set.
6. `grep` on the webster stencil line: call 4's output cut it off.
