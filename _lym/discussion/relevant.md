# Relevant files

- `docs/gate-farm.md` — the farm's setup, pairing, SSH transport and limits that D10 extends to peers
- `pattern/PATTERN-gate-farm.md` — the farm run's rule that `## PATTERN changes` rewrites for peers
- `pattern/PATTERN-lym-release.md` — the release rule D9 carries over peer links unchanged
- `internal/lymrelease/doc.go` — what a linked machine, a pin and a verified release are
- `internal/machinecli/cli.go` `newReleaseCommand` — the operator verbs and tent refusal D1's `lym peer` verbs follow
- `internal/farmlisten/doc.go` — the listener's release offer and install that D9 reuses
- `internal/farmcore/doc.go` — placement decisions as pure table-tested functions, where D7's rules go
- `internal/heddleengine/glossary.md` — the farm and release lines D1 and D10 change
- `internal/gateslot/template.yaml` — the `gate.farm` keys and defaults D3 builds on
- `internal/gatecli/farmmachine.go` `writeFarmMachineSetup` — drops a hub from other farm machines on pairing, the rule D3 removes
- `internal/farmserve/ramroot.go` — mounts the RAM root, which D6's own-user mode mounts in a user namespace
- `internal/farmwire/messages.go` — the Hello fields naming a machine
