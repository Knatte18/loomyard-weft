# Missing-program skips of an upkeep farm pass end when the farm carries the program

`upkeep-farm-skip-end` · Note · enhancement, gate, farm

Depends on: [`farm-dotnet-on-path`](design-farm-dotnet-on-path.md), [`upkeep-on-farm`](design-upkeep-on-farm.md)

## Seen (2026-12-04, upkeep-on-farm Code-Bouncer round 1, F1 and F4)

`upkeep-on-farm` keeps an upkeep farm pass whose tests skip for any program `missingToolSkip` matches, with no end condition.
Today that lets the three .NET upkeep tests that start a test farm of their own skip on the farm for "dotnet is not on PATH".
Once `farm-dotnet-on-path` puts dotnet on the farm, such a skip would still pass silently.
The three tests were also never shown to pass inside a farm run, nor given a skip that names why a test farm cannot start there.

## Idea

Tie the standing of a missing-program skip to the toolchains the farm reports, so a skip for a program the farm carries fails the pass.
No language is named in code; the list comes from the farm or a config key.
Then run the three .NET farm tests inside a farm run once: either they pass, or they skip with a reason naming why a nested test farm cannot start on the farm.
