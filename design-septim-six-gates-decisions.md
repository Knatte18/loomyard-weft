# Decide how many whole gates Septim runs at once

`septim-six-gates-decisions` · Note · feature

Depends on: [`septim-six-gates`](design-septim-six-gates.md)

The report `docs/research/farm-new-cpu-gate-times.md`, section "Three, four and six at once", finds that Septim holds three whole gates at once, not the six its run slots offer.
Two rounds of three passed in 121 to 124 s. Six at once filled the farm's 16,384 MB RAM root, and so did four with one `tier1` run of another task beside them.

Findings that ask for a decision:

1. **How many whole gates may run at once on Septim.** The figures speak for three. With six slots, gates that arrive together fill the RAM root and take the verdict from every run on the farm; two runs of other tasks were hit in these rounds. Short runs need far less, so a limit on whole gates alone would keep the other slots for them.
2. **Whether more than three gates are worth the memory.** Six would need about 40,000 to 45,000 MB, against the 32,093 MB WSL has. The caches and the runs' files take over half of what three gates use. The CPU is already at 95 % or more for about 80 of the 122 s three gates take.
3. **Whether the farm should count what a whole gate takes.** It reserves 2,048 MB for a slot's programs, and a gate takes 3,000 to 3,600. It keeps 1,024 MB of the RAM root free per run, and a gate adds 1,800 to 2,100. It checks the free space only when it lets a run in, so gates that arrive together all get in.
