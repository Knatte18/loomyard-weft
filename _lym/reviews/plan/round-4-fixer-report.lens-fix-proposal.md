```yaml
lens: fix-proposal
outcome: reported
```

**Task:** challenge the F10 proposal that the fixer applied as proposed (card 3's two missing-layer rows).

**LOW: the two rewritten rows duplicate each other and an existing row**
- **Changed text:** `_lym/plan/03-operator-refusals.md`, Tests, the `ARequiredLayerMissingStartsNoSession` and `ALayerMissingSinceTheApprovalStartsNoSession` bullets.
- **Problem:** the second row is now "the same `cfg`, `tenter`, check error and wants" as the first. Both drive the same path as `ARefusedStartStartsNoSession` (`internal/shuttleengine/tenter_test.go:241`): a check error joined with `tenting.ErrRefused` goes to `refusedStart`, no strand is added and the refusal is marked. The only addition is that the injected error passes through.
- **Rule broken:** the test-economy rule says no two tests cover the same behaviour.
- **Consequence:** an implementer following the card writes two identical rows. No planned row reaches `RequiredLayerMissing` or either new `refusedStart` branch.
- **Limit on the fix:** the record's entry "Card 3's missing-layer rows inject an opaque error, not tenter's text" names both rows. Dropping or merging one therefore needs the parent's say, and the review states the same. This is something to note in the fixer-report, not a change to make on the fixer's own authority.

No other breakage from the proposal:
- The opaque error text satisfies the table's non-empty `wantErrText` rule.
- `refusedStart` wraps with `%w`, so `wantErr opaque` matches.
- The cards name the two rows nowhere else.

Tool calls:
- One `grep` over `_lym/plan/0*.md` for the row names and `RequiredLayerMissing`, because the context did not show whether other cards refer to them.
