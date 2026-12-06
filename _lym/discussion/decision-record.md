## Goal

```markdown
## Seen (orch, 2026-12-06)

- On the farm septim, `TestFarmPair` (`internal/gatecli/pair_integration_linux_test.go`) fails: `ssh -G` exits 255 with
  `Bad owner or permissions on /etc/ssh/ssh_config.d/20-systemd-ssh-proxy.conf`.
  The same test passes with `--host local`.
- On septim that file is a symlink owned by root to `/usr/lib/systemd/ssh_config.d/20-systemd-ssh-proxy.conf`, root-owned, mode 0644: nothing is wrong with it.
- The farm runs tests as `lymfarm-run` inside a user namespace (`/etc/subuid` maps 100000:65536).
  Inside that namespace root-owned files read as owned by the overflow uid, so ssh's owner check on its system config fails.

## Idea

- Tests that run `ssh` or `ssh -G` pass `-F none` or their own config file, so the system config is never read; or the farm's namespace maps host root.
- Any repository whose farm-run tests call ssh meets the same, so a fix in the farm sandbox is worth weighing against one per test.

## Where (orch, 2026-12-06)

- The call is production code: `internal/gatecli/farmssh.go` runs `ssh -G -- <destination>` to read the resolved login, and `-G` reads the system config.
  A test-side `-F none` would change what the verb checks, so the fix more likely belongs in the farm sandbox's user namespace.
- Until it is fixed every run whose gate covers `internal/gatecli` fails its farm verify on `TestFarmPair` and passes with `--host local`;
  a local override of `gate.farm.enabled` or `gate.tiers` in a task worktree is refused.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - default-owned-copy-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
