# The operator's Septim setup doc, the overview's farm keys and the glossary's farm line

`farm-docs-glossary` · Task · feature, docs, heddle, gate · draft

Decision record: [Sketch](decision-farm-docs-glossary.md)

Depends on: [`farm-self-update`](design-farm-self-update.md), [`farm-chooser`](design-farm-chooser.md), [`autonomy-level-full`](design-autonomy-level-full.md)

Filed from the Sketch `remote-gate-farm`.

Takes: Every code part of the project, landed. D19 whole: docs/gate-farm.md with the .wslconfig and wsl.conf settings, the Windows hibernation and fast-startup settings, the pairing step and its pasted command, the desktop shortcut and the caller's inbound port, and the statement that the farm installs its own packages, toolchain and updates and refuses to start while swap, a mounted Windows drive or interop is on, with the cause in the shortcut's window; docs/overview.md naming gate.farm.enabled and gate.farm.listen; internal/gateslot/doc.go listing the farm lease as a slot form. D20 whole: the glossary line for farm.
Delivers: The one place the operator reads to set Septim up, and the farm term in the glossary.
Exports: none.

The part changes these packages:

- docs (about 250 changed lines)
- internal/heddleengine (about 2 changed lines)
- internal/gateslot (about 10 changed lines)
