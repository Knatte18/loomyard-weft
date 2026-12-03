The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/kwinplace/child.go:35: wrapped break: // ArmVerbName is the reed verb that plans a window's desktop before its launch, told the placement child's
internal/kwinplace/child.go:81: wrapped break: // Arm runs the arm verb for the window about to be opened for worktree of the hub at hubPath, titled title,
internal/kwinplace/contract_test.go:188: wrapped break: // TestContract_TheRealKWinAppliesAsRecorded moves two throwaway windows onto a desktop that is not current
internal/kwinplace/doc.go:42: wrapped break: // The window takes the desktop it lands on as its home unless it was placed on a stand-in anchor,
internal/kwinplace/recordings_test.go:2: wrapped break: // It also plans, places and seats windows over the recordings of desktop B3, and pins the arm report reader,
internal/kwinplace/recordings_test.go:98: wrapped break: // recordedLooseFirst, recordedLooseSecond and recordedLooseThird are the windows that sit in no tile of B3
internal/kwinplace/report.go:137: wrapped break: // ParseArmReport returns nil when the lines of an arm run say its script waits for the window,
internal/kwinplace/retile.go:52: wrapped break: // Seated holds the untiled windows put into a free tile of the desktop they sat on or a later one,
internal/kwinplace/scripts.go:42: wrapped break: // It puts that window on the desktop of id desktop and on the output named tilingOutput,
internal/kwinplace/seat.go:24: line length: // planSeats returns where the hub's untiled windows go: each into the first free tile of the desktop it sits on or a later one.
internal/kwinplace/watch.go:45: line length: // Seat puts, under the placement lock, the hub's untiled windows into free tiles of the desktop they sit on or a later one.
internal/kwinplace/watch.go:48: line length: // No tiled window moves and no tiling changes, so a tile a closed window left stays free unless an untiled window takes it.
internal/reedcli/armwindowchild.go:2: wrapped break: // The verb plans, before a terminal window is launched, the desktop the window opens on,
internal/reedcli/window.go:3: line length: // Under window placement it first has `arm-window` plan the window's desktop, then hands the window to the placement child.
internal/reedcli/window.go:76: wrapped break: // The window is that of process pid, titled title and opened on the absolute dir,
