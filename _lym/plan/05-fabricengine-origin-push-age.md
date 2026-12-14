# Card 5 — fabricengine reads when another machine last pushed a run's records

**Create:**
- `plan:internal/fabricengine#OriginRecordsPushedAt` -> `func OriginRecordsPushedAt(handles *RepoHandles, prime *lymcwd.Location, slug string) (pushedAt time.Time, found bool, err error)`

**Edit:**
- `internal/fabriccli_test#TestInstallRequiredSeams`

**Extends:**
- `internal/fabricengine/doc.go`

**Uses:**
- `internal/fabricengine#snapshotReader.originRecordsTip`
- `internal/fabricengine#OriginRunStatus`

**Intent:**
A run another machine owns shows its pushed records only, with the age of its last push (D3).
`pairteardown`'s run listing already reads such a run's child status from the fetched tip of its records branch through `OriginRunStatus`; what no export gives is that tip's time.

- `OriginRecordsPushedAt` finds the fetched remote-tracking tip of the slug's records branch through the same `snapshotReader.originRecordsTip` `OriginRunStatus` uses, then reads that commit's committer time with one `gitrepo` log read of the tip, limit 1.
  `found` is false when no such tip is fetched; it fetches nothing.
  It takes a slug and returns a time, so fabric stays free of shed and hub view types (PATTERN-fabric-boundary); git runs only here.
- The committer time of the tip is the push age's start: the records branch is pushed by its owner, and the fetched tip is what this machine last saw of it.

Test: `TestInstallRequiredSeams` (tier1) already commits, pushes and fetches a run status on the pair's records branch before it calls `OriginRunStatus`.
Right after that call it calls `OriginRecordsPushedAt` for the slug and wants `found` true and the committer time of the records branch's fetched tip, read with `gitkit` from that tip.

**ImpactSummary:** One new read-only fabricengine export beside OriginRunStatus; one tier1 test gains an assertion.

**Commit:** 5: fabricengine: read when a run's records were last pushed
