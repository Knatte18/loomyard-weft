```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out (F1 and F2 as proposed, plus F3's own change) through the fix-proposal lens.

**LOW — F1, `pattern/PATTERN-lym-files.md` Machine-wide state paragraph, new text "and its start is refused when a write grant reaches such a directory."**
Summary: "such a directory" has no antecedent of that kind, so a reader can take it to mean the per-user lym state directory, and the code guards only one subdirectory of it.
Evidence: the preceding line reads "A worktree's state that lym runs or trusts outside every confinement lives there too:". The only directory it names is "there", the per-user lym state directory. `internal/shuttleengine/tenter.go:295` guards only `filepath.Join(userStateDir, lymdirs.ReedLaunchDirName)`, and `checkSessionStart` refuses a start only when that path is in `report.Writable`.
Concrete case: a policy that grants write to `&lt;user state dir&gt;/hubs` reaches the per-user lym state directory, yet the session starts. The sentence, read the second way, says it is refused.
A wording that names the directory holding that state, such as "when a write grant reaches the directory that holds that state", closes the gap. The bullet at the F2 site states the per-directory guard correctly.

F2: no finding. Each name it cites holds: `guardedPaths` in `shuttleengine`, `removeGoneLaunchScripts` in `pairteardown` at `internal/pairteardown/reedsession.go:117`, and reed's `Down` at `internal/reedengine/lifecycle.go:886`. No other sentence in the file contradicts it.
F3, fixed differently as two sentences: no finding. "The Rule names the exceptions, each in a bullet below." holds, since the Rule line names two exceptions and each has a bullet.

Throwaway repositories created: none.

Tool calls:
- Read `internal/shuttleengine/tenter.go` lines 240–300. My context had only grep hits for `guardedPaths`, not the body of `checkSessionStart`, and I needed it to see what refuses the start.
