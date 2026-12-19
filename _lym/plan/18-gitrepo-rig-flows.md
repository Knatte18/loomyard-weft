# Card 18 — gitrepo-rig-flows

**Create:**
- `internal/gitrepo/broadrig_test.go`
- `internal/gitrepo/flows_integration_test.go`
- `plan:internal/gitrepo#NewRigRepo` -> `func NewRigRepo(t testing.TB) string`
- `plan:internal/gitrepo#NewRigRemote` -> `func NewRigRemote(t testing.TB) (remote, clone string)`
- `plan:internal/gitrepo#RigClone` -> `func RigClone(t testing.TB, remote string) string`
- `plan:internal/gitrepo#RigCommit` -> `func RigCommit(t testing.TB, dir, rel, content string) string`
- `plan:internal/gitrepo#RigRefSHA` -> `func RigRefSHA(t testing.TB, dir, ref string) string`
- `plan:internal/gitrepo_test#TestReadsFlow` -> `func TestReadsFlow(t *testing.T)`
- `plan:internal/gitrepo_test#TestLocalWritesFlow` -> `func TestLocalWritesFlow(t *testing.T)`
- `plan:internal/gitrepo_test#TestPushAndFetchFlow` -> `func TestPushAndFetchFlow(t *testing.T)`
- `plan:internal/gitrepo_test#TestRemoteRefsLockFlow` -> `func TestRemoteRefsLockFlow(t *testing.T)`
- `plan:internal/gitrepo_test#TestTreeStreamFlow` -> `func TestTreeStreamFlow(t *testing.T)`

**Uses:**
- `internal/gitrepo/doc.go`
- `internal/gitkit#MustRun`
- `internal/gitkit#CommitFile`
- `internal/gitrepo_test#publishedClone`
- `internal/gitrepo_test#newRepoWithRemote`

**Extends:**
- `docs/benchmarks/test-cut-landing-fabric.md`

**After:**
- `17-gitrepo-rules`

**Intent:**
Give `internal/gitrepo` its one rig (D5) and fold its per-operation tier1 tests into the family flows D6 names; card 23 deletes the per-operation tests the flows hold and moves every other builder onto the rig.

The rig, `internal/gitrepo/broadrig_test.go`, is an untagged support file of package `gitrepo`, since its scratch repositories need no `hubforge` (D5);
its exported names are visible to the external test package `gitrepo_test` too.
`NewRigRepo` makes a repository on `main` with one commit; `NewRigRemote` a bare remote and a clone of it with a published commit; `RigClone` another clone of a remote;
`RigCommit` writes and commits a file through `gitkit.CommitFile` and returns the commit; `RigRefSHA` reads a ref's commit through git.
They take the shapes of `newRepo`, `newRepoWithRemote`, `cloneFromBare`, `publishedClone` and `featureClone`, which card 23 replaces with them.

The five flows live in `internal/gitrepo/flows_integration_test.go`, a `tier1` file of package `gitrepo_test`, since the rig's support file holds no test function.
Flows, each a tier1 test of `gitrepo_test` (`tiergate.Require(t, 1)`) over the rig with `t.Run` steps, entering through the exported `gitrepo` API and asserting outcomes and repository state, never message text (D6):

- `TestReadsFlow`: the reads of `ancestry_integration_test.go`, `blobread_integration_test.go`, `firstparentreads_integration_test.go`, `gitreads_integration_test.go`, `reportreads_integration_test.go`, `remote_integration_test.go`, `worktree_test.go` and `gitrepo_test.go`,
  bar a read `parity_test.go` holds, which is no step (D6).
- `TestLocalWritesFlow`: commit, empty commit, path commit, stage, merge, replay and history writes, reset, and the own-branch plumbing's local half.
- `TestPushAndFetchFlow`: push, leased push, the push round, the destination (with the in-process tracking writes as `7fb00112a` leaves them once merged), remote branch and tag delete, fetch and pull.
  D6 lists retry in this flow, but it is no step: an external test reaches neither the unexported `pushSleep` nor `pushMaxAttempts`,
  so `internal/gitrepo/pushretry_integration_test.go`, in package `gitrepo`, stays and holds it.
- `TestRemoteRefsLockFlow`: the remote-refs lock's interleavings, keeping the child-process entry points `push_test.go` declares.
- `TestTreeStreamFlow`: tree streaming and packing.

A new git effect extends its family's flow (D6).
`internal/gitrepo/parity_test.go` and `internal/gitrepo/gogit_test.go` stay (D6), and the source scans `gogitcaller_test.go` and `noforceadd_test.go` stay (D7).
The five flows raise the package's count before its cut card: run `lym gate baseline raise github.com/Knatte18/loomyard/internal/gitrepo --reason <why>` naming them and their subtest calls, and add the line to the figures file (D8).

**ImpactSummary:** Test-only inside internal/gitrepo: a new rig file and five tier1 family flows; production code and the kept parity and go-git tests are untouched.

**Commit:** 18: Add gitrepo's rig and its five family flows
