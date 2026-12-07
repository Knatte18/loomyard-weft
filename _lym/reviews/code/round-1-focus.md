---
round: 1
focus:
  - "internal/gatecli/farmmachine.go, renderPackagesProbe and lackingPackages: for every name debianPackagePattern admits (arch-qualified, virtual, version-suffixed), does the dpkg-query output match the wanted name, or can an installed package be reported lacking on every pairing?"
  - "internal/gatecli/farmmachine.go and pair.go: is the package set pair probes everything a new hub needs from the root setup script (compare renderFarmSetupScript and the toolchain libraries), so that 'needs no setup step' holds? Which per-hub inputs besides packages does the script depend on?"
  - "writeFarmMachineSetup: the shared script is rendered from the latest pairing's public key and port and from every recorded hub's packages. What happens when hubs resolve different identity files, when a recorded hub is removed or moved, or when one recorded entry or the record file is bad?"
  - "pair.go, the probeErr switch and the later start: are unreachable, refused key, changed host key, probe timeout, missing bash or dpkg, and a non-zero remote exit each handled as farmdoc.go and docs/gate-farm.md state, and is the printed text right for each (including farm_trusts_key and farm_lacks in the JSON result)?"
  - "Callers of sshRefusal and readers of the old per-hub setup script location: does any message, doc, command help or code path outside the diff still point at `.lym/farm/lymfarm-setup.cmd` or describe a per-hub script, and does wrapping errFarmKeyRefused change behavior elsewhere?"
  - "The amended board entry says a new hub reuses the machine's pairing and sets up token, listener and packages over SSH with no new script. Does the diff do that, including for a hub whose packages differ, and for a farm machine that is paired but down?"
  - "pair_integration_linux_test.go: does every pairing in the test write the per-user state directory inside an isolated location rather than the operator's own, and does the path the test computes match the one the started process uses?"
---
Seed focus from the decision record and the committed diff; no round has been judged yet.
