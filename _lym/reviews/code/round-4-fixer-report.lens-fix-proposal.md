```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the two proposals the fixer applied as written (F1 credentials-shape check, F2 summary text).

Proposals fixed as proposed: F1 and F2.

**Finding 1 — MEDIUM — `selfreading_contract_test.go`, the new shape-check loop (`expiresAt` branch)**
- **Summary:** The check fails on an absent `expiresAt`, though the reader accepts that case.
- **Evidence:** `accountAccessToken` has the doc line "A login that records no expiry gives its token unchecked", and it skips the expiry check when `ExpiresAt == 0`. A real login with no `expiresAt` key therefore works with the reader. In the new loop `credentials.OAuth["expiresAt"]` is a nil `json.RawMessage` for an absent key, and `json.Unmarshal(nil, &expiresAt)` returns an error ("unexpected end of JSON input"). The test then reports `t.Errorf` for a file the reader handles correctly. This is the case the review's `fix` text asked for ("does not decode into an int64"), but it contradicts the reader's own contract.
- **Case:** a credentials file `{"claudeAiOauth":{"accessToken":"x"}}`. The reader returns the token. The contract test fails.
- **Caveat:** the Claude Code shape this machine writes has `expiresAt`, so the false failure would show only if Claude Code stops writing it. That would be real drift in `loginWithToken`'s shape (its file always writes it), but the reader tolerates it.

**Finding 2 — LOW — same loop, `json.Unmarshal(data, &credentials)` branch**
- **Summary:** A file with no `claudeAiOauth` key slips through as a missing field, not a shape failure.
- **Evidence:** `credentials.OAuth` is a nil map, and indexing it yields nil `RawMessage`s. The `accessToken` check does flag that, because `json.Unmarshal(nil, ...)` errors. So drift is still caught, with the message "accessToken is not a non-empty string" instead of naming the renamed `claudeAiOauth`. This is a message-precision issue only, with no escape.

**Finding 3 — LOW — the `t.Skip` ordering in `TestUsageEndpoint_Contract`**
- **Summary:** The shape loop runs before the expiry skip, so a drifted file never reaches the token search. That is the intended behaviour.
- **Evidence:** `t.Errorf` does not stop the test, so the later search still runs and may skip. The test is then marked failed and skipped at once, and Go reports it as failed. No wrong result follows.

**F2 (summary text):** the replacement text is accurate. The deleted recording is gone, and `source.yaml` is the only source file. No sibling still names `both-windows.json`: I checked the single `Recordings` bullet in the context's grep output, and the `Tests` section lines shown do not name it.

**Overall:** the one real finding is Finding 1, a MEDIUM. Fix it by decoding `expiresAt` only when the key is present (`raw, ok := credentials.OAuth["expiresAt"]; if ok && json.Unmarshal(raw, &expiresAt) != nil`), or accept the strictness knowingly.

No throwaway repositories created. I made no further tool calls; my context already held every file I needed.
