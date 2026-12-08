# Finalize gate never narrows: a one-line change runs every landing tier whole

`finalize-gate-scales-with-change` · Task · enhancement, gate, landing, dotnet · starting · Worktree-Create

Depends on: [`landing-batch-late-arrival`](design-landing-batch-late-arrival.md)

Imported from [issue #405](https://github.com/Knatte18/loomyard/issues/405).

## Seen

A .NET hub landed two one-file changes: a help string built from existing defaults, and a test helper that lists source files through git.
Each Finalize gate ran tier0 and the slow tier1 whole, about 12.5 minutes, of which tier0 whole took under two.
The default `finalize` key is `{tiers: [0, 1], scope: all}`, and nothing in the gate config narrows it by what the change touches:
`risk.low_paths` narrows only keys of scope `diff`, and the dotnet scoper's impact closure is used only by computed, `--base` and `--card` scopes.
A hub that wants a short landing for a small change must narrow Finalize for every change, large ones included.

## Expected

The landing gate scales with the change.
A change whose impact closure is small, or whose paths a hub marks low risk, runs only the tiers and test classes the closure reaches at Finalize,
while a change that touches project files, shared types or high-risk paths still runs every landing tier whole.
A slow tier runs at landing only when the closure reaches one of its test classes.

## Workaround

Narrow the `finalize` key by hand for every run, or accept the full landing gate for every change.