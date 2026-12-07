# Shells killed in runs leave core dumps the desktop crash handler processes

`test-dash-core-dumps` · Task · bug, enhancement, gate

Depends on: [`pyt-septim-farm-trial`](design-pyt-septim-farm-trial.md), [`typescript-scope-row`](design-typescript-scope-row.md), [`npm-lock-dependency-kind`](design-npm-lock-dependency-kind.md), [`typescript-red-first-docs`](design-typescript-red-first-docs.md), [`quarry-typescript-alphabet`](design-quarry-typescript-alphabet.md), [`redfirst-dotnet-clr-crash`](design-redfirst-dotnet-clr-crash.md), [`farm-pair-venv-warning`](design-farm-pair-venv-warning.md), [`farm-uv-go-tiers`](design-farm-uv-go-tiers.md)

Two gate fixes bundled by triage.

## Core dumps from shells killed in runs

### What was seen (2026-12-07)

On Neve, `coredumpctl list --since -3h` held 65 core dumps of `/usr/bin/dash`, SIGSEGV and SIGABRT in pairs,
while lym runs and their gate calls ran;
KDE's crash handler (`drkonqi-coredump-launcher`, 16 processes at once)
and systemd-coredump processed each one, at a load average of 55 on 12 cores.

### Idea

Find which test or lym path kills a shell with SIGSEGV or SIGABRT,
and run test children with core dumps off (`RLIMIT_CORE` 0),
so a deliberate kill leaves no core for the desktop's crash handler to process.

## Per-call test counts in `lym gate report`

### What was seen (2026-12-07)

After pyt's farm trial landed, the pass and fail counts of its pytest calls could not be read back:
`lym gate report` gives runs and times per call,
and the traces holding the counts lived in the task worktree, which teardown removed.

### Idea

Record each gate call's test counts where `lym gate report` reads them, so a landed run's counts survive its worktree.
