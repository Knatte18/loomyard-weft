# Read the records history for the dropped-entry check through git

The check that a decision record dropped no entry (`recordHistory`, `internal/loomcli/projectrecord.go`)
read the records branch's history in process through go-git, twice.
`TrailerCommits` decoded every first-parent commit to find replace trailers,
and `CommittedAnchoredFileHistory` then ran go-git's file-filtered log, which diffs whole trees.
That cost grows with the records branch:
on 13 156 commits, `lym loom validate-discussion` took 37.6 s of wall time and 44.6 CPU-seconds
(`docs/research/hub-services-cpu-profile.md`).
This change has git do the history walks.

## What changes

- `internal/gitrepo` gains three reads that run git:
  `FirstParentSHAs` (`git rev-list --first-parent`),
  `FirstParentPathCommits` (`git log --first-parent` over one path)
  and `FirstParentMessagesContaining` (`git log --first-parent --fixed-strings --grep`).
  Each is pinned in `cmd/lym/gitrepoboundary_test.go`.
- `fabricengine.TrailerCommits` and `fabricengine.AnchoredFileFirstParentHistory` use them,
  so their other callers, the weaver state history among them, switch too.
- `recordHistory` reads the record's first-parent history once, and cuts it at the newest replace or returns it whole.
  `recordHistoryFrom` becomes a pure function of the trailers and the versions.
- `fabricengine.CommittedAnchoredFileHistory` is deleted, since the check was its only caller.
- `pattern/PATTERN-gitrepo-client-boundary.md` and `internal/gitrepo/doc.go` say when a local read runs git.
- Separately, the session-name tests in `internal/shuttleengine/claudeengine` now unset the process's own
  Claude config directory, so they read only their temporary `HOME`.

## Design decisions

- **Ask git rather than bound the go-git walk.**
  The new reads still cover the whole first-parent chain, so no starting commit has to be identified.
- **The uncut history is now the first-parent history.**
  A version committed only on a merged side branch is no longer held to the record.
  The merge commit that brought it is held if it changed the record against its first parent.
- **User git config.** Both `git log` reads pass `--no-show-signature`,
  since `log.showSignature` would otherwise put signature lines into the parsed output.
- **Literal pathspec.** The path walk passes `:(literal)`, so a record path is never read as a glob.

## Tests

- `TestFirstParentReads` (`internal/gitrepo`) covers the three reads over a history with a merged side branch,
  including a signed commit under `log.showSignature`.
  The signed case needs `ssh-keygen`.
- `TestRecordHistoryCut` compares `recordHistoryFrom` with literal expected versions.
- `TestAnchoredFileFirstParentHistory` now covers that an uncommitted edit stays out of the history.
- The subtest for the deleted `CommittedAnchoredFileHistory` goes with it.

## To check by hand

- **Speed.** Time `lym loom validate-discussion` on a long records branch at the merge base and with this change.
  This description states no before-and-after figures, so the speed-up is unshown here.
- **Signed records commits.** `internal/gitrepo/firstparentreads.go`:
  a `git log` parse that inherits `log.showSignature` breaks.
  Confirm that both log reads there turn it off.
- **Pattern wording.** `pattern/PATTERN-gitrepo-client-boundary.md`:
  the new bullet must not limit git-backed local reads to its two reasons, since other local reads also run git.
- **Unrelated test change.** `internal/shuttleengine/claudeengine/sessionname_test.go`:
  the config directory isolation is outside this change's purpose. Confirm it should land with it.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
