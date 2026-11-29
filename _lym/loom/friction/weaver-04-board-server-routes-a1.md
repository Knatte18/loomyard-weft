Card 4 board-server-routes: card text against PATTERN-tolerant-records and the test-only-code guard

The card asks POST /api/write to refuse an unknown top-level key, which means DisallowUnknownFields, and PATTERN-tolerant-records bars that call in production code.
The batch gate flagged it, so I dropped the refusal, decoded the body with json.Unmarshal, and recorded the departure in a Pattern-Departure trailer on the fix commit.
The journal and the plan's Shared Decisions also expected card 4 to clear the four boardengine entries in testOnlyCodeAllowed.
The guard only visits packages that main imports, and boardserve is not imported until card 6, so those entries stay until then; I first added boardserve entries that the guard then reported as stale, and removed them.
