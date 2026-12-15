```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the board entry's goal points (code-scope lens).

**Decisions (goal points of the board entry; the record has no `Added after Discussion` entries)**
- G1: the broker's records request gains Bolt board commits of paths, with host-side rules.
- G2: the broker's records request gains Bolt and records pulls, with host-side rules. Seen names the pulls in scope as every verb that fetches or pulls the records store: `Bolt.Pull`, `PullThenCommitWritten`, `PullWeft`, boltreplay and realign.
- G3: a `fabricengine` seam takes the broker route inside a tent. It covers the board commits from the callers outside fabricengine, and those pulls.
- G4: host-side locking cannot deadlock with the board and records write locks the tented verb holds.

**Per change**
- strandbroker `request.go`: new ops in the comment; `Skip` and `SkipDetail` on `GitAnswer` → G1, G2.
- strandbroker `decidegit.go`: `checkGitRequest` gets board-commit and pull shapes; `decideGit` admits them; `refuseEmbedded` is reworded → G1, G2. The rewording is forced by the new board op.
- strandbroker `handler.go`: the board ops read Bolt facts with no HostGit, the deferred close is nil-guarded, and `runGit` dispatches to Bolt → G1, G2.
- strandbroker `doc.go`, `client_test.go`, `decide_test.go` → forced by G1 and G2.
- fabricengine `hostgitrequest.go`: new op kinds and `OnBolt`, the result's Skip fields, the `readHead`→`readHeadFacts` refactor, the records-pull dispatch, the retry wording → G1, G2. The refactor is forced, since hostbolt reuses it.
- fabricengine `hostbolt.go` (new): `ReadHostBoltFacts`, `RunHostBoltOperation` → G1, G2 host side, and G4 (no write lock on a commit).
- fabricengine `hostrecords.go`: `runHostRecordsPull` → G2 host side, and G4 (no records write lock).
- fabricengine `tentrecords.go`: `TentHost` routes, `InstallTentHost`, `tentBoardRoute`, `pullOwnRecordsOnHost`, `commitBoardPaths` → G3. The committer→`TentHost` rename is forced by the four routes.
- fabricengine `bolt.go`: `Commit`, `CommitWritten`, `CommitPathsHeld`, `Pull` and `PullThenCommitWritten` are routed; `commitWrites` is extracted → G3, G4 (the lock order in `pullOnHostThenCommitWritten`).
- fabricengine `recordsgit.go`: `PullWeft` is routed → G3.
- fabricengine `doc.go` and `broadhostgitrequest_linux_test.go` → forced by G1–G3.
- creelcli `hostrecords.go` (`TentHost`, `PullRecordsOnHost`, `CommitBoardOnHost`, `PullBoardOnHost`, `askHostGit`), creelcli `doc.go`, and `cmd/lym/main.go` (the install) → G3 wiring.
- `PATTERN.md`, `pattern/PATTERN-strand-broker.md`, `pattern/PATTERN-tent-git-writes.md`, `docs/overview.md` → forced rule-document updates for G1–G4.
- Unrequested scope found: none.

**Per decision**
- G1 is built by the board-commit changes in strandbroker, hostbolt, creelcli and bolt.go.
- G2 is built for `board-pull` and `records-pull`.
- G3 is built only in part. Board commits go through the `Bolt` methods, and a grep found no other board-commit path outside fabricengine. The pulls of `Bolt.Pull`, `PullThenCommitWritten` and `PullWeft` are routed. Two verbs that fetch the records store and replay or realign the board are not (findings 1 and 2).
- G4 is built by the lock split: the host takes no write lock on a commit, and the tent asks for a pull before it takes the write lock.

**Findings**

1. MEDIUM, scope, `internal/fabricengine/bolt.go:157` (`Bolt.Push` / `PushRecorded`): a tented board push still fetches the records store and runs boltreplay and realign in process.
   - The board entry's Seen counts every verb that fetches or pulls the records store, boltreplay and realign by name, and its Idea asks for the broker route.
   - The diff leaves the push retry path in process.
   - Evidence: `retryBoltPush` fetches at `internal/fabricengine/pushclassified.go:1025`, then `replayBoltOntoUpstream` (`pushclassified.go:1059`, calling `replayBolt` at :1078) or `realignOrReplayBoltOntoUpstream` (`boltrealign.go:117`, calling `realignBolt` at :140) moves the board.
   - The tented caller is `boardengine/sync.go`'s `syncBoard` step, which calls `bolt.Push(push)`.
   - `_lym/landing/summary.md`'s "Left out" lists `Bolt.Push`. No ruling or `Added after Discussion` entry records that exclusion.
   - Fix: route the push retry's fetch and replay through the host, or have the parent rule the exclusion.

2. MEDIUM, scope, `internal/fabricengine/recordsgit.go` and `pull.go` (`Fabric.Pull`): the records side of the pair pull is not routed.
   - `Fabric.Pull` fetches and fast-forwards the records store. Tented callers reach it: `fabriccli/weft_verbs.go:382`, `battencli/land.go:112`, and `hubpull.go:130` through `pullPairSide`.
   - Only `Fabric.PullWeft` takes the new route.
   - `summary.md` names this exclusion as "Left out", reasoning that the code store fetch fails in a tent anyway. Seen counts every verb that pulls the records store, so the exclusion narrows the goal with no recorded ruling.
   - Fix: route the records side of `Fabric.Pull`, or have the parent rule the exclusion.

Tool calls:
- grep of `pushclassified.go`, `boltrealign.go`, `replay.go` and `pull.go` for fetch, replay and realign sites: to confirm the push retry fetches and replays, which the manifest did not cover.
- grep for `StageAndCommit`, `CommitAnchoredPaths` and `CommitRecordsPaths` outside fabricengine: to check that no board commit skips the routed `Bolt` methods.

No throwaway repositories created.
