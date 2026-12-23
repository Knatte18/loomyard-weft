# Run the release gate before a deploy installs anything

A production deploy on a machine that holds a release key installed the new `lym` first and ran the release gate afterwards.
A failed gate then left the machine on a `lym` with no signed release, which the farm refuses.
Such a deploy now builds `lym` into a temporary directory, runs `lym gate test --wait --gate release`,
and only on a pass syncs the plugins, installs that binary, signs the release and starts the farm listeners.

A failed build, gate call or pre-install check now installs and signs nothing.
The red-gate error says so and names the way forward.
A deploy on a machine without a release key, and `--dev`, run the same steps as before.

## Design decisions

- The installed `lym` runs the gate, so the hub's farm listener and config stay as they are.
  The release tests build the `lym` they test from the checkout.
- With no `lym` installed, the newly built one runs the gate under `--host local`,
  so that no farm listener is started from the temporary build directory.
  For the same reason `lym gate test` no longer pairs a hub with a farm machine in any call with `--host local`.
- After the gate, the deploy checks that `HEAD` still names the tested commit, that the tree is clean
  and that the built binary is stamped with the commit.
  A moved `HEAD` installs nothing and exits successfully, leaving the newer commit to its own deploy.
- `lym adopt` can no longer take a successful deploy to mean that `lym` is current.
  It reads the state again and warns when the installed `lym` still predates the prime's head.
- The deploy lock is held from just before the install, not during the gate, so the farm serves normally meanwhile.
  A farm call that lacks only the release therefore no longer waits it out while the gate runs.

## To check by hand

- No real signing deploy is covered by the tests of `tools/deploy`, which fake the release gate call.
- In `installAndSign`, in `tools/deploy/signeddeploy.go`, check that a Go bin directory that does not exist yet
  cannot fail the deploy after a green gate with the plugins already synced.
- In the red-gate error of `signedDeploy.run`, in the same file, check the advice for an installed `lym`
  that cannot run the gate at all: move it aside, deploy again, and move it back if that deploy installs nothing.

## Merge danger

**Door:** two-way
**Blast radius:** deploy
