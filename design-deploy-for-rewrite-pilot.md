# Deploy lym so that the new rewrite pilot can start

`deploy-for-rewrite-pilot` · Note · user, deploy

Depends on: [`away-for-auto-and-slack`](design-away-for-auto-and-slack.md)

Deploy the lym on `main`, so that the new pilot of `lym rewrite` runs with the sharpened worker prompt of `rewrite-worker-points` (`4c5459cd0`).
The operator ordered this deploy on 2026-12-23, to run once `away-for-auto-and-slack` has landed.

## Before

- The prime is on a clean `main` equal to `origin/main`.
- `peer-join-and-roles` is not in it: that task must not be deployed between peer part 1 and part 3.

## The step

Run `./update-plugins.sh` from the prime worktree.
It runs the release gate before it installs anything.

## Done when

`go version -m "$(command -v lym)"` names a commit that holds `4c5459cd0` and the landing of `away-for-auto-and-slack`.
Then close this note as done, which lets `rewrite-trial-rest` start.
