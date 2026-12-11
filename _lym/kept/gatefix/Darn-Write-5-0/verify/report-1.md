The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/window-home-follows-move/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/kwinplace.TestFlow_RecordMovedHomes/AWindowInATileOfAnotherDesktopIsHomedThere:
internal/kwinplace/homeread_test.go:140: RecordMovedHomes() mismatch (-want +got):
[]kwinplace.RehomedWindow(
- 	{{Worktree: "t1", Desktop: "B2"}},
+ 	nil,
)
internal/kwinplace/homeread_test.go:147: home of t1 = "d2"; want "d3"
internal/kwinplace/homeread_test.go:155: entry of t1 mismatch (-want +got):
kwinplace.Entry{
... // 2 identical fields
Title:       "T1!",
SettledBy:   1,
- 	Home:        "d3",
+ 	Home:        "d2",
- 	HomeName:    "B2",
+ 	HomeName:    "",
- 	HomeNumber:  3,
+ 	HomeNumber:  0,
- 	OrderKey:    1,
+ 	OrderKey:    0,
- 	LastDesktop: "d3",
+ 	LastDesktop: "",
- 	Output:      "DP",
+ 	Output:      "",
RecordedAt:  s"0001-01-01 00:00:00 +0000 UTC",
}

github.com/Knatte18/loomyard/internal/kwinplace.TestFlow_RecordMovedHomes/AWindowWithNoHomeIsHomedWhereItIsTiled:
internal/kwinplace/homeread_test.go:140: RecordMovedHomes() mismatch (-want +got):
[]kwinplace.RehomedWindow(
- 	{{Worktree: "t1", Desktop: "B2"}},
+ 	nil,
)
internal/kwinplace/homeread_test.go:147: home of t1 = ""; want "d3"
internal/kwinplace/homeread_test.go:155: entry of t1 mismatch (-want +got):
kwinplace.Entry{
... // 2 identical fields
Title:       "T1!",
SettledBy:   1,
- 	Home:        "d3",
+ 	Home:        "",
- 	HomeName:    "B2",
+ 	HomeName:    "",
- 	HomeNumber:  3,
+ 	HomeNumber:  0,
- 	OrderKey:    1,
+ 	OrderKey:    0,
- 	LastDesktop: "d3",
+ 	LastDesktop: "",
- 	Output:      "DP",
+ 	Output:      "",
RecordedAt:  s"0001-01-01 00:00:00 +0000 UTC",
}

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
