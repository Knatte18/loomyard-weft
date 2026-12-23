# Run the release gate before a deploy installs anything

A production deploy on a machine that holds a release key used to sync the plugins and install the new `lym` first,
and only then run the release gate.
A red gate left the machine on a `lym` with no signed release:
every session already ran the untested build, and the farm refused the machine's runs until a later deploy passed.
Even a green gate kept the farm closed to the machine while it ran.

Such a deploy (`tools/deploy`) now goes in this order:

1. The checks it already made: a clean tree and a pushed commit.
2. Read the release's plugin files, and build `lym` into a temporary directory outside the Go bin directory.
3. Run the release gate on the checkout.
4. Check that `HEAD` still names the commit and that the tree is still clean.
5. Sync the plugins, install the binary from step 2, sign the release and start the farm listeners.

A failure before step 5 installs and signs nothing.
The error of a red gate says so and names the way forward.
A deploy on a machine without a release key, and `-dev`, work as before.

## Design decisions

- **The installed `lym` runs the release gate.**
  Another build would drain the hub's running farm listener and reconcile the hub's config to itself.
  The release tests still test the new commit:
  the gate builds the `lym` they use from the checkout's `cmd/lym`, on this machine and on a farm alike.
  With no `lym` installed, the newly built one runs the gate.
  When the installed `lym` is too broken to run it, the error says to remove that binary and deploy again.
- **A moved `HEAD` installs nothing and still exits 0**, with a message that says to deploy again.
  The deploy already treated a commit that lands meanwhile as no failure,
  since an error would halt the caller over a commit whose own deploy follows.
  The check now stands before the install, so `signRelease` no longer makes it.
- **A tree that became dirty during the gate fails the deploy before the install.**
  The plugins are copied from the working tree, and the gate leaves minutes in which someone can edit it.
- **The deploy lock is held from just before the install**, not during the gate, since the farm serves normally until then.
- **A refusal to sign can still follow the install**, as when no earlier release and no connected farm gives a serial to start from.
  The way out of that one needs an installed `lym`, so the check stays after the install.
- **`awaitsOnlyTheRelease` in `lymnet/farmcore` is left as it is and is still used**, though rarely:
  when the installed `lym` has no signed release, as after an earlier red gate, or when none was installed.

## Tests

`TestSignedDeploy_InstallsAndSignsOnlyAfterAGreenReleaseGate`, in the new `signeddeploy_test.go`,
deploys to one machine four times over a real git checkout and a real build, with the gate's outcome scripted:
a red gate with no `lym` installed, a commit landing during the gate, an edit during it, and a green gate.
No test of the package covered the order of a deploy.
It replaces `TestReadReleaseSource_TarsTheReleasePluginsTrackedFiles`, whose assertions it makes on the release that is written,
and the two moved-`HEAD` rows of `TestSignRelease`.

The package's tests now make more git calls than before, since every deploy the test makes calls git and builds a program.
The rise is stated with `lym gate baseline raise`.

## Not run

No production deploy was made with the new order.
The first one on the machine that signs releases shows the real gate call, the install and the listener restart together.

## Merge danger

**Door:** two-way
**Blast radius:** deploy
