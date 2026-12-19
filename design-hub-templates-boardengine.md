# Copy boardengine's test hubs from shared hubforge templates

`hub-templates-boardengine` · Task · enhancement, gate, testkit · starting · Worktree-Create

## Goal

Cut the git processes `internal/boardengine`'s tests start by copying their start hubs from shared `internal/hubforge` templates,
as c141625ac did for `internal/fabricengine`, `internal/pairteardown` and `internal/landingshed`.
A template is built once per test binary and each test copies it.

## Measure

`lym gate report`'s `package_costs` gives the package's `git_calls`, `processes` and CPU per tier;
state the before and after figures from its latest rows in the change description.

## Limits

- Every test keeps what it proves: no assertion dropped, nothing replaced by recorded behaviour.
- Touch `internal/hubforge` only for a template shape the package needs that no registration has; name it in the description.
- Add no test function.
