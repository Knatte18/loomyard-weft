---
round: 1
focus:
  - "internal/gatefixer/await.go poll loop: settle whether a failing poll that ignores the wait's deadline can stretch a wait past what callers with a fixed wait budget expect (internal/websterengine/verifyfixer.go, internal/gatecli/detachfixer.go, internal/weaverengine/run.go, internal/gatefixer/rowgate.go), and whether the retry change reaching every Await caller, not only rowWrap.wait, matches the goal."
  - "internal/gatefixer/await.go: settle whether the retry covers every failed read the goal lists (reply stat, TurnEndedAfter, StrandLive) and nothing the goal does not mean to retry, such as the spawnedAt parse or engine lookup before the loop, and whether a persistent failure in a read that precedes the timeout check can still end the fixer only through the failure limit."
  - "Existing tests that drive Await into an error (errorRows in internal/gatefixer/await_test.go and tests in callers such as websterengine, weaverengine, gatecli): settle whether they still check what their names say now that an error needs pollFailureLimit polls in a row, and whether any runs on a real clock and now sleeps."
  - "internal/gatefixer/await_test.go pollFailureRows: settle whether the two rows pin the off-by-one at the limit, the reset of the count after a successful poll, and the deadline-ignoring behaviour the commit message claims, or whether a claimed behaviour goes untested."
  - "Wording of the new comments in await.go and doc.go and the commit message: settle whether each claim (for example that a read failing for a moment never ends a healthy fixer) matches what the code does, and whether the Root-Cause trailer names the real cause."
---

The diff is one commit (6345f472d) touching internal/gatefixer/await.go, await_test.go and doc.go. The decision record holds only a Goal: a bounded retry of failed polls before ending the fixer. Await is shared by several callers besides rowWrap.wait, so most of the risk sits in how the deadline-ignoring retry interacts with their wait budgets and tests.
