# P8 Gate tier runs on a farm: Septim's WSL2 takes gate slots through a farm server

Rendered 2026-12-03 14:22 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-farm`](design-gate-farm.md) · Age 3d · Lane `fast` · Owner `neve`

Groups the entries filed from the Sketch `remote-gate-farm`: farm-core-connect, farm-tier-run, farm-runner-namespaces, farm-runner-seccomp-env, farm-start-probes, farm-chooser, farm-pair-bootstrap, farm-provisioning, farm-caches-modules, farm-self-update, farm-docs-glossary.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.
