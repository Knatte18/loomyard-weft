```yaml
lens: existing-paths
outcome: reported
```

**Paths traced, per decision**

- D2 — `requireBoardAtUpstreamTip` reading `refs/heads/<branch>` of records bare: breaks on a one-repository base; record covers it (survives as decided).
- D2 — `commitRelocatedBinding` `git push --force origin HEAD` under the records store's `remote.origin.push refs/heads/*:refs/lym/heads/*`: breaks as-is (handler's experiment `.scratch/pushrefspec/run.sh` showed it lands on `refs/heads/main`); record covers it.
- D2 — `relocateHub`/`hubAt` with `CodeBare == RecordsBare` under one root: survives (both fields rebased from the same path).
- D2 — `originNamespaceAt` / `namespaceAnswers` process cache keyed by store path: survives (a copy is at a fresh path, read fresh; template's cached entries name only template paths).
- D2 — `packRepositories` (`repack --cruft`, `pack-refs --all`) over the origin's `refs/lym/*` and the store's `refs/remotes/origin/*`: survives (no path-bearing packed refs).
- D2 — `cloneHub`'s `Bolt.Push` of the clone's board commit: survives (namespaced push reaches `refs/lym/heads/main`).
- D3 — template build's `cloneHub` of second hub inside the build: survives provided hubforge calls `cloneHub` with a container under root and no `Cleanup` (D3's bound says so).
- D3 — copy bringing the second board to the folded tip via the production `Bolt.Pull`: **breaks** (see F1).
- D3 — `RegisterTeardown` for both hubs after `tb.TempDir`: survives (LIFO holds).
- D3 — `findRootReference` over the second clone's config/gitdir files/reflogs: survives (text files relocated).
- D5 — `SharedHub`/fingerprint: survives (no shared form for registrations).
- D7 — the gate's carry of a green run over an unchanged tree: **breaks** the stated mechanism (see F2).
- D7 — tier 2 `-count=1` (`gateslot/doc.go:59`): survives (Go's test cache cannot replay a tier 2 cost line).
- D8 — `scankit.callSites` on a package-level `hubforge.Registration{...}` literal: survives (a literal is no call; only Build's calls count).

**Findings**

F1 — MEDIUM — design
Location: `_lym/discussion/decision-record.md` D3 ("it then brings the second hub's board to that pushed tip")
Summary: After the first board's amend + force-push, the second board's HEAD and the new tip have diverged; the production `Bolt.Pull` returns a skip on a diverged Bolt rather than moving it, and D3 does not say how the second board reaches the tip, so a copy using the board's own pull leaves the second board diverged and dirty.
Evidence: `internal/fabricengine/bolt.go:337-339` ("A Bolt dirty with any other file, or diverged, cannot be brought up to date: it returns a non-empty skip"); `internal/hubforge/template.go:478-479` (amend + force push).
Fix: D3 names the step as a fetch followed by a hard reset of the second board onto the pushed tip (fixture git), and states that its old HEAD is dropped on purpose since the amend replaced it.

F2 — MEDIUM — design
Location: `_lym/discussion/decision-record.md` D7 ("two uncached `lym gate test` runs" / "a `measured` time from that run shows the run reached the tests instead of Go's test cache")
Summary: Tier 2 already runs with `-count=1`, so Go's test cache cannot replay a cost line; the cache that can is the gate's own carry of an earlier green run over an unchanged tree, and the record never names `--no-carry` (which the study's own method used), so the prescribed run over an unchanged merge-base tree can produce no new `latest` entry at all.
Evidence: `internal/gateslot/doc.go:59-60` ("`-count=1`, so `go test` keeps no result cache; the gate's own green record carries a pass over an unchanged tree instead"); `lym gate test --help` `--no-carry` ("run every tier of the call even where its last green run covers the unchanged tree"); `docs/research/test-git-call-sources.md:28` method uses `--no-carry`.
Fix: D7 names the command `lym gate test --tier 2 --no-carry <packages>` and ties the `measured` check to the gate's carry instead of Go's test cache.

Tool calls:
1. Read `Bolt.Pull` signature and `PullThenCommitWritten` in `internal/fabricengine/bolt.go` — to learn how the existing pull treats a board whose HEAD is off its upstream; manifest held only `Push`.
2. Read `Bolt.Pull`'s doc comment (`bolt.go:325-346`) and grep `runPull` — to confirm the diverged-board skip; the previous call stopped before the doc.

Throwaway repositories created: none.
