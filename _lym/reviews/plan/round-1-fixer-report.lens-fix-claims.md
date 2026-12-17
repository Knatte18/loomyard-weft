```yaml
lens: fix-claims
outcome: reported
```

fix-claims check of this round's changes to the plan cards: no findings.

The added or rewritten claims hold against HEAD:

- **Card 8:** `tarballFiles` is the only test-file `LayoutOf` caller that stays outside `farmwire`. The named `doc.go` sentence range covers every moved symbol in that file.
- **Cards 9–11:** the `Guards` field names match `gaterun.Guards`. The farm sends `FrameProvisionState` in answer to a release as well as to provisioning, and `hub.provision` reads no frame.
- **Card 12:** `.hold` equals `gaterun.PrebuiltHoldSuffix`.
- **Card 15:** the kept tests that turn a guard or a prebuild on are all in rows card 14 moves out.
- **Card 16:** both files are 0600 today, and `IsLink` is used only in `trim_test.go`.
- **Card 18 and the overview:** the `farm` role agrees with card 11 and with D6.

Tool calls:

1. Grep for prebuild settings in the tests, the `farmlang` constants in card 7 and other `LayoutOf` callers. My context had no search for multi-assign `Prebuild`, no card 7 constant lines and no repository-wide caller list.
2. Grep and span of `internal/farmwire/doc.go`. My context showed only lines 60–80, not the rest of the file.

I created no throwaway repositories.
