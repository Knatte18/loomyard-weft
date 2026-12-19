```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1–F5 change set agrees with its surroundings and covers each finding's whole set.

**Findings whose set I left unchecked:** none.

**LOW:** `internal/slackengine/export_test.go:56` is a twin of the F1 seam that was left as it was.
- `NewBridgeSender` still fills `peerDirs` with `peerengine.Dirs{}, errors.New("the test names no peer link")`. This is a hand-written error of another module, the same shape F1 removed from `readySlackBridge` in `internal/creelcli/cli_test.go`.
- My search for hand-written errors in `peerDirs` seams in `*_test.go` found this as the only remaining one.
- It appears to predate the branch, since `git log -L` over those lines showed no commit since `529159ce1`. The review did not name it.

The other sets agree:
- **F2:** the text I searched that ties machine mail to the slack button (role file, post help, refusal text, `slackengine/doc.go`, the pattern rule) names the link route.
- **F4:** I found no other statement of the `--wait-reply` usage that disagrees.
- **F5:** no `CarriesMail` reference remains. Both readers of the record now use `MailMachines`.

Tool calls, each a search or history read my context did not hold:
1. `git grep` for hand-written `peerDirs` errors in tests (F1's set).
2. `git grep` for text tying mail to the button (F2's set).
3. `git grep` for `CarriesMail`, `MailMachines` and the `--wait-reply` wording (F4 and F5).
4. `git log -L` and `grep` on `export_test.go`, to see the seam and whether the branch added it.
