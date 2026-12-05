# lym report landed --extract spins at full CPU and writes nothing

`report-landed-extract-hangs` · Task · bug, report · running · Code-Burler-Review

## Seen (board tidy 20261205T120105Z)

`lym report landed --slug landlock-trial-binaries --extract .scratch/rec/landlock-trial-binaries` ran at 99% CPU for over two minutes without creating its directory, and was stopped.
A retry for `old-layout-hub-way-forward`, with the resolved path of `.scratch`, was cut off after 110 seconds with nothing written.
The tidy agent read the archive tags in `loomyard-weft` with git instead.

## Idea

Find the loop or the slow walk in `--extract` and make it finish in seconds on a landed slug, with a test over an archive tag.