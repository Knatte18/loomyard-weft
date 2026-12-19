---
round: 1
focus:
  - "Scope against the answer key: the goal covers the git processes started by all of internal/loomcli's tests. Check the package's test files for start hubs still built up after a template copy or forged without one, and settle whether the claim in _lym/landing/summary.md that every remaining setup has a single copier holds, including setups shared by several tests or table cases through a helper."
  - "Measure section and change description: the decision record asks for before and after figures from lym gate report's package_costs rows. Settle what _lym/landing/summary.md states against that requirement, whether its figures match the rows (git_calls, processes, CPU, per tier), and whether an after figure was obtainable."
  - "awaitHubRegistration's Build compared with the old newAwaitHub: settle whether each copy holds the same start state as before (board entries, run statuses, plan-ahead mark, board upstream, status file, lock files, status commit on the pair's branches and whether it is on any remote), and whether anything built once now carries the template's own paths, environment, config or timestamps into a copy."
  - "Every test keeps what it proves: for each caller of newAwaitHub, including those in parkedrun_integration_test.go and integration_parkedresume_test.go, settle whether any step or assertion depended on setup running per test under that test's environment or seams, and whether the tmux-tier or integration tests among them were run on the changed tree."
  - "Comments, names and the commit message against the diff: the awaitHubRegistration, newAwaitHub and awaitHub comments, the sentence about the pair hub's missing upstream that survived the rename, and the stated count of six callers."
---

Seed pass. The diff is one commit touching two test files in internal/loomcli; internal/hubforge is unchanged.
