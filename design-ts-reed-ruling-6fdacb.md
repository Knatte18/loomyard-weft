# Decision for ts-reed: Accept internal/reedcli tier2 against the 15 s target as it stands, with no further test cuts. The fixer re-runs the board entry's granted two tier2 runs per package on the final commit (lym gate test --wait --no-carry --host local --tier 2 ./internal/reedcli -- -count=1 -v, and the same for ./internal/reedengine, one at a time in the foreground), replaces the description's tier2 figures that predate the review round with them and their load averages, and states that the reedcli target was accepted on its light-load run because its times follow machine load.

`ts-reed-ruling-6fdacb` · Note · enhancement

The arbiter of run ts-reed ruled finding F4 of round 1 at Code-Bouncer on its own call, and closed the review segment on the ruling.

Ruling: Accept internal/reedcli tier2 against the 15 s target as it stands, with no further test cuts. The fixer re-runs the board entry's granted two tier2 runs per package on the final commit (lym gate test --wait --no-carry --host local --tier 2 ./internal/reedcli -- -count=1 -v, and the same for ./internal/reedengine, one at a time in the foreground), replaces the description's tier2 figures that predate the review round with them and their load averages, and states that the reedcli target was accepted on its light-load run because its times follow machine load.

Follow-up, which the run does not wait on: A tier2 timing of internal/reedcli on a quiet machine would confirm the 15 s target outside this run; the run does not wait on it.
