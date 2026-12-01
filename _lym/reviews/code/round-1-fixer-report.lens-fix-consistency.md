```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens over the round's change set.

**Findings**

1. **LOW**: `internal/farmserve/doc.go:92-94`, the "# Provisioning" text on how a sent Go distribution is kept.
   - The text says the distribution "then takes its version's name there" and lists only the stream bounds.
   - `storeGo` now also refuses a distribution without `bin/go`, replaces a kept version directory that lacks its go binary, and keeps one that has it.
   - `Run` now removes leftover `.incoming-*` staging directories at start.
   - The package doc describes none of these, though it is the one place that describes the Go keeping rule. The new `storeGo` and `Run` doc comments carry the detail, but the package doc is left saying less than the code does.
   - Evidence: `internal/farmserve/doc.go:92-94`, against the `storeGo` and `removeGoStaging` changes.

2. **LOW**: `internal/farmwire/doc.go:61-63`, the "# Provisioning" text on what the caller sends after the candidates.
   - The text says that after the candidates the caller sends a Provision, with the Go stream ended by an empty `FrameGoEnd`.
   - Two changes are missing from it. The listener now sends no Provision to a farm whose Hello protocol differs from `ProtocolVersion`. A failed Go send ends with the connection closed and no `FrameGoEnd`, so an end frame means a whole stream.
   - The second point is a wire-visible contract the farm's unpacker relies on, which is why `FrameGoEnd` must not follow a cut stream. It is stated only in the `provision` doc comment in `farmlisten/provision.go`.
   - Evidence: `internal/farmwire/doc.go:61-63`.

I found no twin that was left stale elsewhere:
- The `findGo` refusal "the farm's next connection to its caller sends it" now holds, because a version directory without a go binary is replaced when the distribution is sent again.
- `goBinaryOf` and `goVersions` still agree.
- The gatecli and gateslot docs match the code: the listener reads `go env` at start, and `gate.farm.packages` is in the template.

**Tool calls**
1. `grep` over `farmlisten/doc.go`, `farmserve/doc.go`, `farmwire` and `docs`, for text describing the changed behaviours. My context held none of those docs.
2. `Read` of `farmserve/doc.go` lines 80-104, to see the "# Provisioning" text the grep located.
3. `Read` of `farmwire/doc.go` lines 50-74, to see its "# Provisioning" text, which the grep also located.
