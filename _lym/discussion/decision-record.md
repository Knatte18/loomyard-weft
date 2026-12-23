## Goal

```markdown
# Run the release gate before a deploy installs anything

## What is wrong

A production deploy (`tools/deploy`, started by `update-plugins.sh`) syncs the plugins and installs the new `lym` first.
Only then does it run the release gate, and it signs the release after that.

When the release gate fails, this machine is left on a `lym` that has no signed release:

- every session and run here already uses the untested build;
- the farm refuses this machine's runs, since it never gets that build's release;
- a `finalize` gate never falls back to this machine, so no run can land, until a fix lands and a new deploy passes.

Even when the gate passes, the farm is refused for as long as the gate runs.

## What to change

A production deploy on a machine that signs releases does its steps in this order:

1. Its present checks: a clean tree, a pushed commit, and the gate check of that commit.
2. Build `lym` to a temporary place outside the Go bin directory.
3. Run the release gate on the commit being deployed.
4. Only when it is green: sync the plugins, install the binary built in step 2, sign the release and start the listeners.

A failed release gate leaves the machine as it was: the old `lym`, the old plugins, the farm still serving, and no release.
Its error says that nothing was installed, and names the way forward.

The deploy checks again before step 4 that `HEAD` still names the commit it built and tested.
When it does not, nothing is installed, and the message says to deploy again.

## Take care

- The gate call must not replace or drain the hub's running farm listener, and must not reconcile a hub's config to the new build.
  Running it with the `lym` already installed keeps both as they are, provided the release tests still test the `lym` built from the new commit;
  check in the code that they do.
  With no `lym` installed yet, the one built in step 2 runs it.
- The deploy lock tells farm calls that a release is on its way.
  Hold it from just before the install, not during the gate, since the farm serves normally until then.
- Special handling that exists only because the release gate ran on a `lym` without a release, such as `awaitsOnlyTheRelease` in `lymnet/farmcore`,
  is left as it is, since another task changes that package; name it in the change description if it is now unused.

## Limits

- A deploy on a machine with no release key, and `--dev`, work as before.
- No new flag or config key.
- Cover the new order in the existing tests of `tools/deploy`: a red gate installs and signs nothing, a green one does both.
- Update the texts that describe the order, such as the package doc of `tools/deploy`.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - missing-go-bin-dir-fails-after-gate (class design, severity MEDIUM, open in rounds 1)
  - red-gate-message-says-remove-installed-lym (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
