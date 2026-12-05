---
round: 2
focus:
  - "internal/orchengine/watcher_compact_test.go: does a test fail when `tickCompacting` checks the turn end before the boundary search, so that a healthy compact whose boundary lands after the phase entry and whose Stop event is stamped after the compact's sending second is aborted?"
  - "internal/orchengine/watcher_compact.go `turnEndAfterSending`: does a test fail when a Stop event stamped at exactly the compact's sending second counts as a turn end after the compact was typed?"
  - "internal/orchengine/state.go `RestAfterAbort`, internal/orchengine/doc.go and the `tickIdle` comment in internal/orchengine/watcher.go: does any text still claim the session rests with no turn running after the handoff-timeout abort?"
---

Focus covers where the round-1 diff stays open to a check, without pre-stating a result.
