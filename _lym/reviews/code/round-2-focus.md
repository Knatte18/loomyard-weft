---
round: 2
focus:
  - "In internal/reedengine/overlay.go, endSessionByNameVia takes the hub-wide server lock and goes through reapSessionVia, which waits for pane children (reapPaneChildren, up to reapExitTimeout). Settle which steps run under the lock, whether sibling session boots and Down can stall behind a wait that guards nothing, and whether the session check, kill-server decision and socket-file removal stay ordered against a boot. Compare with Down's span in internal/reedengine/lifecycle.go."
  - "If reapSessionVia in internal/reedengine/overlay.go has been split or reordered, settle whether ReapSession and EndSessionByName keep their behaviour on every path, including kill errors, listing failures and early returns, and whether the lock is released exactly once on each."
  - "Settle whether the statements about the server lock match the code: the Design decisions section of _lym/landing/summary.md, the EndSessionByName doc comment in internal/reedengine/overlay.go, the acquireServerLock doc comment in internal/reedengine/serverlock.go, and the package doc in internal/reedengine/doc.go."
---
