```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set (lens fix-code-consistency).

Sets left unchecked: none. F1's three texts, F2's design bullet, F3's `signRelease` bullet and F4's test bullet are all updated. No `signRelease` or `writeRelease` caller is left on the old shape, and my search found nothing naming the old test outside `_lym`.

Findings:

1. LOW. Changed text: the `errCheckoutMoved` branch in `tools/deploy/main.go` `run`, and the sentences added to `tools/deploy/doc.go`.
   - The new exit-0, no-release outcome is described only in `doc.go` and the landing summary.
   - `docs/overview.md:1420-1423` and `docs/gate-farm.md:329-331` still name the release gate's result as the only thing that decides whether a release is written ("Only when that call passes does it write a signed release and run `replace-listener`"; "It signs a release only when that call passes; when it fails, `lym` stays installed and no release is written").
   - Both sentences remain literally true as necessary conditions. A reader would still expect a passing gate to give a release.

Outside my lens: the same early `return nil` also skips `startListeners`, though the new `lym` has already drained the running listeners (`main.go`, comment above `readHubFarms`). The deploy now reports success in that state.

Tool calls (no throwaway repositories created):
- One grep for release-signing and HEAD-moved references outside `tools/deploy`: my context held no repository-wide docs search.
- One read of `docs/overview.md:1412-1430`, `docs/gate-farm.md:322-340` and a grep of `pattern/PATTERN-lym-release.md`: my context did not hold those texts.
