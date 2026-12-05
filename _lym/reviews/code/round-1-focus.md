---
round: 1
focus:
  - "internal/farmserve/namespace_linux.go, launch_linux.go, sandbox_linux.go: does every per-run proc, tmpfs and bind mount work inside an unprivileged user namespace, and does the runner mask the install directory and RAM root stores and drop ambient capabilities so a run's commands cannot unmount a mask or reach another run's files?"
  - "internal/gatecli/farmssh.go, pair.go and cmd/lymfarm/main.go: does every path refuse a root destination or a root-run lymfarm with a message naming the farm user, including user forms such as `ssh://root@host`, `root@host` and an empty user?"
  - "internal/gatecli/pair.go setup script: does it do every root step once (sshd, farm user, directories, fstab tmpfs RAM root), authorize the hub key for the farm user only under `restrict` and `from=`, and remove an earlier root authorization? Is it safe to re-run and quoted correctly?"
  - "internal/farmserve/provision.go, serve.go, dependencies.go, update path: is every remaining need for root (server stop, build store, slot cgroups, update, upkeep) given an unprivileged way or a setup-script step, and does anything still call apt-get, chown, setuid or similar that fails as the farm user?"
  - "Deleted tests and testdata (apt integration, rootprep, farmdotnetrootmode, lymbin farm tests, apt-get testdata): is behavior that still exists and guards something critical left without a test, and does any removed or changed assertion (see the Loosened-Check trailers on 9768784a8) hold up against its stated cause?"
  - "docs/gate-farm.md, docs/overview.md, PATTERN.md, pattern/PATTERN-gate-farm.md, pattern/PATTERN-test-isolation.md: do they describe the new setup and the migration of an existing root-paired farm, and do they and the code comments avoid naming the tooling that wrote the change?"
  - "_lym/landing/summary.md Merge danger section: are the Door and Blast radius calls covered by the diff, given changes to the farm wire format (farmwire ProvisionState field removal), gateslot config and template, and the pairing destination rules another binary reads?"
---

The decision record is a board entry alone, so its Goal and its Design and Open-for-the-run sections are the measuring stick.
Focus covers the root-free runner, the setup script, the root refusals, leftover root needs and the test removals.
