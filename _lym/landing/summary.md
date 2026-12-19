# deploy: release the commit read before the build

A production deploy that signs a release now reads the commit and the `ly` plugin files it releases before it builds lym.
Before, it read both only after the build and the release gate had run.
A commit landing on the checkout during that time moved HEAD,
so the release named a commit the installed lym was not stamped with, and the deploy refused the release with "lym is installed and no release is written".
Two landings close together on `main` hit this: the first one's deploy failed even though the second one's deploy releases a tree that holds its commit.

## What changes

- `pushedGate` returns the HEAD it checked against `origin/main`,
  and `readReleaseSource` reads the release from the checkout at that point: the commit, the plugin ref, the plugin tar and its tree hash.
- `writeRelease` signs and writes that source with the installed lym's digest, stamp and serial, and reads no git state of its own.
- `signRelease` splits its stamp refusal in two.
  A lym with no revision stamp keeps the `-buildvcs=false` way forward.
  A lym stamped with another commit means HEAD moved before the build stamped it, which leaves a short window between the read and the start of `go build`;
  that refusal's way forward is to deploy again.

## Design decisions

- The release is read from the working tree before the build, not from git objects at the commit.
  The plugin tar is still written by `lymrelease.WritePluginTar` from files on disk,
  and the stamp check catches a HEAD that moves between the read and the build.
- Two Land rows' deploys already run one at a time, since each Land row holds the hub's land lock for its whole body.
  The race was between a deploy and a landing's own commit onto the checkout, which takes no land lock.
  This change makes the deploy indifferent to such a commit instead of making the landing wait for the deploy.
  Blocking a landing for the length of a deploy's release gate would hold every landing for that time.
- The release gate still runs on whatever tree the checkout holds when it starts.
  After a commit lands, that tree holds the released commit, so it tests a superset of it.

## Tests

- `TestReadReleaseSource_KeepsTheReleaseReadBeforeALaterCommit` in the new `tools/deploy/releasesource_test.go` is a new top-level test.
  No test of the package covered reading a release from a git checkout.
  It reads a release from a temporary repository, commits a plugin change on top, and checks that the signed release still names the first commit and that the plugin tar holds the first content.
- `TestSignRelease`'s `LymStampedWithAnotherCommit` row now expects the deploy-again refusal.

## Check by hand

The full production deploy runs only on a machine that holds the release key.
To check it, run the deploy there and land a commit onto the checkout while its release gate runs.
The deploy should sign a release of the commit it started from.

## Merge danger

**Door:** two-way
**Blast radius:** deploy
