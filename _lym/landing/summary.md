# Document the gate farm's setup, its config keys and the farm term

Adds the operator's setup page for a farm machine, names the farm's config keys in the overview, and adds the farm term to the glossary.

## What changes

- `docs/gate-farm.md` (new) is the one place the operator reads to set up a Windows machine running WSL2 as a gate farm.
  It gives the `.wslconfig` settings (`networkingMode=nat`, `vmIdleTimeout=-1`, `swap=0`, `memory=24GB`, `guiApplications=false`),
  the `wsl.conf` settings (`[automount] enabled=false`, `[interop] enabled=false`),
  turning off Windows hibernation and fast startup, the caller's inbound port, and the pairing step with its pasted PowerShell command and desktop shortcut.
  It states that the farm installs its own packages, Go toolchain and updates,
  and that the server refuses to start while swap or a mounted Windows drive is on or `wsl.conf` lacks `[interop] enabled=false`,
  with the cause shown in the shortcut's window.
- `docs/overview.md` names `gate.farm.enabled` and `gate.farm.listen` beside `lym gate farm pair` and links the setup page.
- `internal/heddleengine/glossary.md` gains the line for **farm**.
- `internal/gateslot/doc.go` already lists the farm lease under its own heading, so it is unchanged.

## Design decisions

- The setup page's settings and refusal causes are taken from the server's start probes in `internal/farmserve/probe.go` and from `lym gate farm pair`, so the page states what the code enforces.
- The page names the hibernation and fast-startup steps from the study in `docs/research/gate/septim-farm-study.md`; no test reaches them.
- The caller's inbound port is described from how `lym gate farm pair` picks it; the firewall step itself is the operator's.

## Merge danger

**Door:** two-way
**Blast radius:** docs
