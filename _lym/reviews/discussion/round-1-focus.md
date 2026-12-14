---
round: 1
focus:
  - "D3/D4 command route: settle what each shipped `install` command needs to run on a fresh Ubuntu 24.04 machine and whether D3, D6 and the table order supply it, including the downloader the vendor scripts are fetched with, any non-interactive switch, the rustfmt component and what `cargo install cargo-nextest` needs to build. Check also whether the exact command for each program is decided and pinned, or left to Plan."
  - "D4 and Constraints, apt route per row: for each row in internal/langtable/languages.yaml, settle which programs its machine block names, by which route, and whether the noble version is usable for a hub of that row. Apply the reasoning that gave Go no route to nodejs/npm (see docs/typescript-hub.md on which node installs a farm accepts) and to the .NET SDK. Check the statement that uv and Rust ship no apt package at a usable version on noble against the archive and its pin. Check how the farm block's `system_packages` of a row relate to what this machine needs."
  - "D4 and D6, unpinned facts: the version, package and installer-behaviour claims in Constraints (noble versions, installer target directories and profile edits, tenter's exports). Settle whether each states an observed result and where it is pinned."
  - "D6 accounts and token: settle what the report says on a new machine whose account registry is empty, and whether the Goal's `a logged-in Claude account` need is then checked at all. See RegisteredAccounts in internal/shuttleengine/claudeengine/accountregistry.go and its callers in internal/machinecli."
  - "D5: settle what the verb does on a machine with no live hub or before the first clone, what `gate.scoper` and `gate.farm.toolchains` values that name no usable row yield, and whether the config of a hub's prime alone is the right bound for both the language items and the kernel items."
  - "D2 and D3 attack surface: settle whether the stated bound covers what the verb can run and with which privilege, including the unattended vendor scripts fetched at run time, and whether a terminal test plus a typed yes holds against the ways an agent or the orch in a lym session could reach a terminal."
  - "Acceptance criteria: settle whether every behaviour the Decisions rest a claim on has a named test intent and tier or a `Review:` doc statement, without asking for per-case tests."
---

The record was written in autonomous mode, so its picks have had no operator check.
The entries above aim at facts the design rests on for a fresh machine, which is the case the verb exists for.
