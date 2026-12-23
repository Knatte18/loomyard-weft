# gitrepo: remove the dead push code and fold the read, parity and tree stream tests

`cut-gitrepo-dead-push-reads` · Task · enhancement, git · running · Code-Burler-Review

Decision record: [Sketch](decision-cut-gitrepo-dead-push-reads.md)

Depends on: [`test-cut-fault-study`](design-test-cut-fault-study.md)

Filed from the Sketch `landing-fabric-cut-redo`.

Takes: Parts G1 and G2 of D11, one part by the operator's decision of ten parts. Builds the gitrepo clauses of D9. Of D8 it builds the Reads, Parity and Tree stream flows with their rows that must survive, the removal of the tests of the dead push code, and the fate of TestCurrentSHA and the cache-count steps. The location test of PushLockPath drives PushCoalesced: rewrite it over PushRebaseFree or drop it under D2. childBodies in testmain_test.go loses its last user. TestGoGit_StandaloneRepo, TestMixedBackend_RepackBetweenCommitAndRead, TestUpstreamSHA and TestRemoteFetchRefspecs keep their names, or the part changes their mentions in PATTERN-gitrepo-client-boundary.md and PATTERN-single-repo-hub.md. TestObjectStore_ReleaseReturnsPackIndexMemory stays. The waits D11 gives for tent-out-5-rest and lym-long-lived-heap-cut are met; the latter landed as commit 7a855cdab. The hub orch holds the task as a draft until the verdict of test-cut-fault-study is read, and changes the part first if D2 changes.
Delivers: Push, PushCoalesced, pushWithRebaseRetry, ErrPullRebaseFailed with its error type, and pushSleep are gone with their tests; fixtures publish through PushRebaseFree; shared fixtures stand in one helper file; the pinned entry and the comment on Push in cmd/lym/gitrepoboundary_test.go are gone; three broad flows hold the read side and the per-operation read tests are gone.
Exports: No production symbol is added. Test helpers only, used by the package's own tests.

The part changes these packages:

- internal/gitrepo (about 480 changed lines)
- cmd/lym (about 5 changed lines)
