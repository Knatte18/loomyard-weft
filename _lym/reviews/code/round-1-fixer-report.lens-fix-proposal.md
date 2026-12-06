```yaml
lens: fix-proposal
outcome: reported
```

Lens: fix-proposal. Task: challenge the reviewer's proposals the fixer applied as proposed. I found one concrete breakage, in F1.

## Findings

### [BLOCKING] A trim of one CPython's marker deletes wheels another CPython's marker still lists
**Changed text:** `internal/farmwire/dependency.go` `WheelHeldFile` and `wheelHeldFiles`, the per-CPython marker `held/<name>/<version>/<cpXY>` (F1 as proposed). The affected code is `internal/farmserve/python.go` `cacheItems` and `heldWheelsItem`.

**Summary:** Two markers of one package version can now list the same wheel, and a trim removes a listed wheel with its marker, so the other marker is left held with a wheel gone.

**Evidence:**
- `fittingWheel` keeps `py3-none-any` wheels for every CPython. A pure-Python package such as `mcp-1.17.0-py3-none-any.whl` is listed by both `held/mcp/1.17.0/cp312` and `held/mcp/1.17.0/cp313`.
- Both markers write `wheels/mcp-1.17.0-py3-none-any.whl`, because the wheel directory is flat.
- `heldWheelsItem` makes each marker its own `itemHeldWheels` item, with that wheel in its `parts`.
- `cacheItems` also counts the wheel's bytes once per marker, so `held` is overcounted.
- `trim` picks the least recently used item. `removeItem` removes the marker first and then its `parts` (`doc.go`: "its marker, removed first, with the wheels it lists").
- That deletes the shared wheel while `held/mcp/1.17.0/cp313` still exists.
- `missingDependencies` then counts the cp313 package as held and sends nothing, and the farm's offline `uv pip install` finds no wheel.
- This is the failure F1 set out to remove, now reached through trim. Before F1 there was one marker per version, so no wheel was shared.
- No test covers it. `TestCacheItemsOfEachLanguage` has a single marker, and its listing names a cp312 and a cp313 wheel that are not shared.

**Case to build:**
1. Hold two markers that both list `wheels/x-1.0-py3-none-any.whl`.
2. Trim with only the older marker chosen.
3. Observe the wheel gone and the second marker present.

A sound change makes a wheel part of an item only when no other marker lists it, or removes a marker's wheels only when no surviving marker lists them.

### [LOW] An unlisted wheel stays a stray item after a shared-wheel trim
**Changed text:** `cacheItems`' `listed` map, which is built across markers.

**Summary:** Any fix for the finding above must keep `listed` correct across markers. Today it is a plain set, so a wheel shared by two markers is treated as listed and is never a stray item. That is correct only while both markers exist.

**Evidence:** `python.go` `cacheItems`, `listed[wheel] = true` for each marker's parts.

### Challenged and holding
No further breakage found for F3, F5, F6, F7, F8 or F4's text.
- F3: the visit-based follow keeps every project group and follows registry extras only when an edge's `extra` key asks. I found no case it breaks.
- F5: `markUsed` runs while the grant holds slots, so no trim races it.
- F6, F7, F8: the table rows and the `{root}` placeholder behave as intended.

## Throwaway repositories created
None.

## Tool calls
1. `sed -n 55,135p internal/farmserve/trim.go`. I read it to confirm that a trim removes a chosen item's wheels with its marker. My context lacked `trim.go`.
