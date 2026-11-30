# Card 1 — hub-workspace-layout

**Create:**
- `plan:internal/fabriclayout#WorkspaceFolder` -> `type WorkspaceFolder struct`
- `plan:internal/fabriccore#WorkspacePair` -> `type WorkspacePair struct`
- `plan:internal/fabriccore#HubWorkspaceFacts` -> `type HubWorkspaceFacts struct`
- `plan:internal/fabriccore#BeamWorkspaceLayout` -> `type BeamWorkspaceLayout struct`
- `plan:internal/fabriccore#HubWorkspaceLayout` -> `type HubWorkspaceLayout struct`
- `plan:internal/fabriccore#LayOutHubWorkspace` -> `func LayOutHubWorkspace(facts HubWorkspaceFacts) HubWorkspaceLayout`
- `plan:internal/fabriccore#BeamWorkspaceFile` -> `type BeamWorkspaceFile struct`
- `plan:internal/fabriccore#StaleBeamWorkspaces` -> `func StaleBeamWorkspaces(files []BeamWorkspaceFile, kept map[string]bool) []string`
- `plan:internal/fabriccore_test#TestHubWorkspaceLayout` -> `func TestHubWorkspaceLayout(t *testing.T)`

**Extends:**
- `internal/fabriccore/doc.go`

**Edit:**
- `internal/fabricengine#hubWorkspaceFolders` -> `func hubWorkspaceFolders(l *lymcwd.Location, primeName string, names map[string]string) (fabriccore.HubWorkspaceLayout, error)`
- `internal/fabricengine#hubWorkspaceFolder` -> `func hubWorkspaceFolder(hubPath, name, dir string) (fabriclayout.WorkspaceFolder, error)`
- `internal/fabricengine#regenerateHubWorkspace`
- `internal/fabricengine#removeStaleBeamWorkspaces`
- `internal/fabricengine_test#TestRegenerateHubWorkspace`

**Delete:**
- `internal/fabricengine#workspaceLayout`
- `internal/fabricengine#beamWorkspace`
- `internal/fabricengine#workspacePair`

**Uses:**
- `internal/fabriccore_test#checkVerdicts`
- `internal/fabriclayout/doc.go`

**Intent:** Move the hub workspace file's layout rules out of `hubworkspace.go` into `internal/fabriccore`, as pure rules over facts the engine reads (D2, D6).
Nothing the regeneration writes, removes or records changes (D5).

`fabriclayout.WorkspaceFolder` is fabric's own folder entry, `Name string` and `Path string` (hub-relative, slash-separated), so the core and, from card 2, the workspace builder share one type in fabric's vocabulary.

`fabriccore.HubWorkspaceFacts` holds what `hubWorkspaceFolders` reads today: the prime's folder, absent when its anchor directory is absent, its label already read (the branch, or the prime's directory name when HEAD is detached); the Bolt folder, absent without a board; the folder names the namer gave, keyed by slug; and one `WorkspacePair` per listed pair the reader kept, with its slug, folder, beam mark, recorded parent worktree and whether its origin record could not be read.
The reader keeps today's skips: a main or prunable entry, a worktree outside the hub, one that does not resolve and one whose anchor directory is absent are left out with today's debug logs, and a stat error other than not-exist is returned.

`LayOutHubWorkspace` is today's rule, moved verbatim:
pairs in slug byte order; a pair's parent is its recorded parent worktree only when that names another listed pair, so a parent that is empty, the prime, itself or no listed pair makes it the prime's;
the hub file lists the prime, then Bolt, then every pair, each pair named by its namer name when set and its slug otherwise;
each beam's file lists the beam, its parent pair or else the prime, Bolt, then every pair whose parent is the beam, each named by its slug;
and the unrecorded slugs are those whose record could not be read.

`StaleBeamWorkspaces` returns, in the order given, the slugs of the beam files to remove: those whose file carries the generated mark and whose slug is not in `kept`.
`removeStaleBeamWorkspaces` keeps its listing, reads and removals through the hub `os.Root`, reads each candidate's mark with `carriesBeamMark`, and removes what the rule names, recording each removal as today.
A file that cannot be read stays as today, before the rule is asked.

`regenerateHubWorkspace` takes the layout from `hubWorkspaceFolders` and converts each `fabriclayout.WorkspaceFolder` to the `vscode.WorkspaceFolder` that `vscode.BuildWorkspace` takes; card 2 cuts that call.

**Tests.**
`TestHubWorkspaceLayout` (tier0, parallel) has rows for: prime, Bolt and pairs in slug order; no prime folder; no board; a namer name and an empty one; a beam with a parent pair, a beam of the prime and a beam with no prime folder; a sub-beam listed only in its parent beam's file and every pair in the hub file; a parent naming the prime, an unlisted pair and the pair itself; an unreadable record listed as the prime's and among the unrecorded; and for `StaleBeamWorkspaces`, a marked gone beam removed, an unmarked one kept and a kept slug kept.
It adds about 0.05 seconds to a tier0 run.

`TestRegenerateHubWorkspace` drops the subtest the rows now hold with no engine read of its own:
`ListsSubBeamsInTheirParentBeamsFileByThemselvesOnlyAndEveryPairInTheHubFile`, whose parent mapping the parent rows hold.
`ListsPairsWithAnUnusableParentRecordInTheHubFile` stays: it alone pins the reader mapping a `ReadOriginFor` error to an unrecorded pair, which the core row is handed as a flag.
`ListsDetachedPrimeUnderItsDirectoryName` stays: the label is the reader's, which no row reaches.
Its other subtests stay until card 2 rewrites them.

`internal/fabriccore/doc.go` gains: the rules of the hub workspace file's layout, which folders each file lists in what order and under what name, and which generated beam files are stale.

**ImpactSummary:** the layout and stale-file rules move to the core with `hubworkspace.go` and `hubworkspace_write.go` as their only callers; the written bytes are unchanged and one tier1 subtest gives way to tier0 rows.

**Commit:** 1: fabric: move the hub workspace layout rules into fabriccore
