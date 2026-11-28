# kwinplace contract test compares every field lym reads with the recordings

`kwinplace-contract-compare-keys` · Note · enhancement, testkit, termwindow

Depends on: [`kde-window-placement-build`](design-kde-window-placement-build.md)

## Seen

In the run of `kde-window-placement-build`, Code-Review round 2 finding F28:
`TestContract_TheRealKWinAnswersAsRecorded` in `internal/kwinplace` leaves fields lym reads uncompared with the recordings: kscreen name, enabled and priority; window desktops, output, minimized and stacking; tile padding and windows.
A renamed `priority` key reads as 0 on every output and the test still passes.

## Idea

Compare field names, not values. Per query line kind, build the set of JSON keys of the payloads (for tiles lines also the keys of the objects in their tiles array) over the real lines and the recorded ones, and assert the sets are equal.
For kscreen, call the runner with `kscreen-doctor -j`, decode its outputs and `neve-kscreen/kscreen.json`, and assert every real output holds name, enabled and priority as every recorded one does.
The test is tier3, the operator run, so the change is compiled only.