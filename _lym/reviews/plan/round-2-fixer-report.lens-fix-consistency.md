```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of this round's change set against its sibling cards, rows and cross-references.

**LOW 1: card 8, the runner and guard text disagree on who sets the merge source.**
- The new `readGuards` text says it "sets `CodeSource` to the parent tip below and `SourceFound` by whether that tip resolved".
- The unchanged `runMergeStart` bullet still says the source is the record's `WarpSource`, "which `HostMergeIn` sets from the parent branch's tip".
- The new "parent tip" paragraph splits the work further: `HostMergeIn` fetches, and nothing says whether the entry or the guard read does the pick.
- The unchanged bullet should say the guard read sets it.

**LOW 2: card 12, the new third Bound reads against the no-follow sentence in the same card.**
- The Bound says "the records sync's commit and the records push run git, and open their own files in the records worktree and its git dir, as outside a host run".
- The "On the host" list says the same sync's records lock, merge record read and correspondence index follow no link.
- "Their own files" can be read as including the commit's lock. Saying "the files git itself writes", plus the push's lock and exclude files, would remove the clash.

No other findings. The new `UseHostRecords(host, own)` signature, `RecordsBranch` replacing `RecordsOnly` (no leftover mention), the new `fabriccore` rules and their users on cards 7, 8 and 12, the overview lines, the hand-written test layouts and card 17's recorded-run assertion agree with their siblings.

Tool calls:
- Read `internal/gitrepo/worktree.go` and `snapshotReader.status`: my context did not show whether card 8's confined status read runs in-process through go-git, which would contradict the F19(2) fix. It goes through `Repo.Status`, not the go-git scan in that file, so I raised nothing; I did not read `Repo.Status`'s body.
