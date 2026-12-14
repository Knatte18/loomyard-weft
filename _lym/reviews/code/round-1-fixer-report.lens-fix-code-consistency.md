```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix's change set against its siblings, docs and tests.

Unchecked sets: none.

1. **MEDIUM**: `refusalPage.Hubs` (`internal/hubview/pages.go`, `lookupHub`). F7's dead end remains on the other hub-level refusal pages.
   - Only the 409 and `Cause` 422 pages get `Hubs`. `loadLayouts`'s "The layouts cannot be read" page and `serveHub`'s new "This layout is refused" page do not.
   - `serveRoot` redirects to the first hub with a shortname and no `Cause`. If that hub's `view.layouts` does not load, or no layout name passes, `/` leads to `/h/<it>`, which answers 422 with only the "All hubs" link back to `/`.
   - No other hub is reachable from the page, which is F7's premise.
   - `serveLayout`'s "This layout is refused" page has no hub links either.

2. **LOW**: `docs/hub-view.md:77`, "The header of a page has one tab per layout and one link per hub."
   - This is stale after F2: a layout whose name is refused now gets no tab (`serveLayout` does `continue`).
   - The sentence the fix added a few lines below says so.

3. **LOW**: `docs/hub-view.md`, the added sentence "each layout page of the hub says why it is refused".
   - Only the frame carries `Refused`. A layout page refused by `validateLayout` renders `refusal.html` with its own error alone and returns before the frame is built.
   - If the only layout with a passing name has a bad tile, the name refusals appear on no page.

Tool calls (3 of 6):
- grep for loopback, origin, `/h/`, `/l/` and `"path"` literals: rerun of F1's search, which the context did not hold.
- grep over docs and hub packages for layout URLs and refusal wording: F12, F13 and F3 siblings in docs my context had not read.
- grep for tab wording and `refusalPage{` sites: F2's doc twin and F7's full set of refusal pages.

No throwaway repository was created.
