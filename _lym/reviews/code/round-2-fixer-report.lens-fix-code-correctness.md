```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F3/F8 change set (comments, `docs/overview.md`, and one added paragraph in the `lym report raddle` help text).

No function body, branch or signature changed, and no test was added. The only runtime change is the added paragraph in the `Long` help string, and the gate over `reportcli`, `reportengine` and `fabricengine` passed.

One finding:

**LOW.** Changed text: "It misses a store added and removed within one folded group, or removed before the baseline." This appears in the `ComputeRaddle` comment, `reportengine/doc.go` (`# Raddle`), both `docs/overview.md` passages and, in the same terms, the `raddle` help text.

The list leaves out one case: a store removed and then re-filed under the same Sketch slug within one folded day group, where the removed store was added in an earlier group.
- The group commit then shows `store.json` as rewritten, not deleted.
- In `listStoredSketches` (`internal/reportengine/raddle.go`), `kept` and `rewritten` are both true, so the old store is never appended and is no longer read.
- The walk goes on to the old store's adding commit and gives that time to the new store as `filed`. The new store can then count the old store's part runs.

It needs a prune and a re-filing of one slug on the same UTC day, so it is rare. It matches neither listed condition. Naming "removed and filed again within one folded group" in those sentences would cover it.

No other findings. The `Bolt.Squash` sentence matches the realign verdict in `fabriccore/boltrealign.go`: a head past the last-held tip replays only when origin holds the tip's twin.

Tool calls: none.
