```yaml
lens: fix-proposal
outcome: reported
```

Checked the reviewer proposals the fixer carried out (F1–F8) for cases where the proposal is itself wrong. One LOW finding.

**LOW: F5, `internal/gatecli/farmdoc.go`, "A build step that read a damaged file of the farm's build cache judges no code either."**
The proposed sentence now ends in "either", but the sentence right before it is "A crash that the rerun repeats on another machine is a failure of the code."
"either" therefore points at a negative statement that is not there; the "judges no code" it means is two sentences up.
Dropping "either" fixes it, as would moving the sentence above the repeated-crash one.

No behaviour case found against F1, F2, F3, F4, F6, F7 or F8.

Outside my lens: the sentence the fixer added to `internal/gatecli/doc.go` under F3 says the run names the files changed since the earlier fixer started, with no exception. With the card fixer off, `settleLiveFixer` stops the fixer and names nothing.

Tool calls: none.
