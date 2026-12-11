```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the F1–F3 change set to `pattern/PATTERN-lym-files.md` for agreement with its surroundings and the sets the findings cover.

Unchecked sets: none. I reran F1's search for the claim and its twins across the docs and Go comments, and found no twin. I reran F2's search for teardown call sites: the only production callers of `RemoveLaunchScriptDir` are `internal/pairteardown/reedsession.go:122` and `internal/reedengine/lifecycle.go:973`, so the bullet names both. F3's set is the Rule line's exceptions, two of them, each with its own bullet. That agrees.

- **MEDIUM**: F1's new lines 72–73, "and its start is refused when a write grant reaches such a directory."
  Summary: "reaches" claims more than the guard does, because a write grant on a directory beneath the guarded path is not caught.
  Evidence: `internal/shuttleengine/doc.go:71-72` says "A directory is probed at its own path alone. So a write grant on a subdirectory or file beneath a guarded directory is not detected." A grant on `reed-launch/&lt;hash8&gt;` is the per-anchor directory itself, and it reaches the state without the start being refused. F2's line 86 ("which a confined session's start refuses a write grant to") is accurate, so the two sentences now say different things about the same guard. A fix in line with the code: "and its start is refused when a write grant names such a directory."
- **LOW**: the same F1 lines, "such a directory."
  Summary: the antecedent is unclear. Line 71's "there" points at the per-user lym state directory, so "such a directory" can be read as that whole directory. Only the reed launch directory is guarded.
  Evidence: `internal/shuttleengine/tenter.go:295` adds only `filepath.Join(userStateDir, lymdirs.ReedLaunchDirName)`. That is the same mismatch F1's review issue raised about the whole state directory. Naming the directory that holds that state (for example "the directory that holds that state") would remove the ambiguity.

No throwaway repositories created.

Tool calls:
- grep across `.md`/`.go` for twin claims ("no grant", "guarded path", "last two bullets", the old bullet text): my context did not show other files that might carry the same claim.
- grep for confinement and write-grant wording in internal, pattern and PATTERN.md, plus `git diff --stat`: to find any other doc stating the guard, and to confirm which files the commit touched.
- `sed` of `internal/shuttleengine/doc.go:62-76`: to read the guard's detection limit, which my context did not hold.
- grep for production callers of `RemoveLaunchScriptDir(`: to rerun F2's teardown-site set.
