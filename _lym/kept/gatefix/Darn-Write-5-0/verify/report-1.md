The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/kwinplace-untiled-window-covers/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/kwinplace.TestRecordings_PlanTakesTheFirstFreeTileOfARecordedDesktop/TheSecondRowOfEightTilesIsFree:
internal/kwinplace/recordings_test.go:138: Plan() mismatch (-want +got):
kwinplace.Placement{
Target:     "5d6bb87b-8f11-4cb4-b721-297136f4e2c2",
- 	Tile:       4,
+ 	Tile:       6,
Overflowed: false,
Warning:    "",
Reason:     "",
}

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
