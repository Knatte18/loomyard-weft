# deploy: a commit landing mid-deploy no longer fails the deploy

A production deploy on a machine with the release key took the commit its release names from HEAD at signing time,
after building and testing `lym`.
When another landing moved `main` during that work, the installed `lym`'s stamp did not match the new HEAD.
The deploy then failed and halted the Land row, although the newer commit holds the earlier one.

## What changes

- The deploy takes the commit from the pushed-work check, and reads the plugin files before it builds `lym`.
- After the release gate passes, it reads HEAD again and signs only when HEAD still names that commit.
- When HEAD has moved, the deploy prints why, writes no release, starts no farm listener and exits 0.
  This applies whether the move came before or after the build stamped `lym`.
- A failed build or release gate still fails the deploy, whether or not HEAD moved.
- With HEAD unchanged, a `lym` with no revision stamp or another commit's stamp is still refused,
  now with a separate message and way forward for each.

`doc.go`, `docs/overview.md` and `docs/gate-farm.md` describe the no-release outcome.

## Design decisions

- A moved HEAD ends in success rather than a release of the earlier commit.
  The build or the release gate may have read the newer commit's files, so neither can vouch for the earlier one.
- The newer commit is released only by a deploy of its own.
  A Land row's landing runs one, but a commit that reaches `main` another way, such as a hand squash-merge, does not.
  The installed `lym` then has no newer release until the next deploy.
- The change adds no locking: two Land rows' deploys already run one at a time under the hub's land lock.

## To check by hand

No test reaches the second HEAD read in `run` or its handling of a moved checkout;
the tests cover `signRelease`'s refusal and `readReleaseSource` on their own.

- A HEAD move before the build stamps `lym`, followed by a passing release gate, should end in exit 0 with no release
  and so not halt the Land row (`run` in `tools/deploy/main.go`, `signRelease` in `tools/deploy/release.go`).
- The build and the release gate in `run` read the working tree, and only commit IDs are compared afterwards.
  An uncommitted change made after the clean-tree check, with HEAD unchanged, is not detected,
  so the release can name a commit other than the tree that was built or tested.

## Merge danger

**Door:** two-way
**Blast radius:** deploy
