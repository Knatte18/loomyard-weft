```yaml
lens: fix-consistency
outcome: reported
```

fix-consistency lens: checking that the round-3 change set agrees with the sibling decisions, criteria and cross-references it touches.

no findings

What I checked:
- **D2's CSP:** the spelled-out policy still agrees with the rest of the record:
  - D2's no-inline rule, which the policy restates, and the stylesheet route and SVG attributes in D2's own text.
  - D1's served `lym view open` mark script (`script-src 'self'`) and D15's reload on change (`connect-src 'self'`).
  - D15's accepted navigation leak, which the policy still does not block.
  - The Constraints `style-src` line and D2's tier0 criterion, now extended with `frame-ancestors 'none'`.
- **D15's new framing sentence:** it agrees with D2's directive.
- **D9's anchor-move rewrite:**
  - It agrees with the Scope line, now "anchor move".
  - It agrees with the D9 tier1 anchor criterion, now with a local beam's slug.
  - D9's untouched autonomy-setter sentence still holds: the move neither waits for nor ends that child.
  - D1's in-flight list and the `EndSubject` and teardown sentence still hold.
- **D1's hung-child split:** it agrees with D10's added sentence on the process id the setter hands back, and with D1's closing-409 sentence. The process id is an addition to that sentence, not a contradiction.

Tool calls: none. My context held every file the lens needed.

Throwaway repositories created: none.
