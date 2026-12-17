# Card 5 — module-records

**Create:**
- `lymnet/internal/records#ReadJSON`
- `lymnet/internal/records#WriteJSON`
- `lymnet/internal/records#UpdateJSON`
- `lymnet/internal/records#WriteFile`
- `lymnet/internal/records#readUnlocked`
- `lymnet/internal/records#writeUnlocked`
- `lymnet/internal/records#acquireForWrite`
- `lymnet/internal/records#jsonMember`
- `lymnet/internal/records#fieldSet`
- `lymnet/internal/records#fieldSet.lookup`
- `lymnet/internal/records#keepUnknown`
- `lymnet/internal/records#isOpaque`
- `lymnet/internal/records#keepUnknownInStruct`
- `lymnet/internal/records#keepUnknownInMap`
- `lymnet/internal/records#keepUnknownInList`
- `lymnet/internal/records#pairOldElement`
- `lymnet/internal/records#encodesAs`
- `lymnet/internal/records#declaredFields`
- `lymnet/internal/records#lastValueByKey`
- `lymnet/internal/records#objectMembers`
- `lymnet/internal/records#arrayElements`
- `lymnet/internal/records#encodeObject`
- `lymnet/internal/records#encodeArray`
- `lymnet/internal/records_test#TestMain`
- `lymnet/internal/records_test#TestARewriteKeepsTheKeysItDoesNotKnow`
- `lymnet/internal/records_test#TestUpdatesAreSerialAndAbortWhole`

**Uses:**
- `internal/state/state.go`
- `internal/state/keep.go`
- `internal/state/doc.go`
- `internal/fsx/fsx.go`

**After:**
- `4-module-test-main`

**Intent:** Package `records` is the module's owner of JSON records and of atomic file writes, with `internal/state`'s contract.

`ReadJSON` takes the shared lock, refuses no unknown key and creates nothing:
a missing file reads as not found, and a missing lock directory reads without the lock.
`WriteJSON` and `UpdateJSON` create the directories of the record and its lock, hold the exclusive lock across the whole rewrite,
and keep every key of the replaced file that the Go type does not declare, by `internal/state`'s merge rules.
A file that does not decode aborts an update before `mutate` runs and is left as it is.
`WriteFile` writes through a temporary file in the target's directory and a rename, with the given mode, making the directory first.
A record is written with mode 0600, as today.
The merge functions restate `internal/state/keep.go`, since the module cannot import it;
the package comment states the contract and names `internal/state` as the rule's lym side.
`ErrRead`, `ErrDecode`, the raw locked `WriteFile` and `EncodeOver` get no counterpart, since nothing in the module needs them.

Tests are `tier0` and add under 1 second to one `tier0` run.
`TestARewriteKeepsTheKeysItDoesNotKnow` guards against lost record data.
Its rows write a file holding unknown keys at the top level, in a nested struct, behind a pointer, in a map value and in a list element,
rewrite it through `WriteJSON` or `UpdateJSON`, and compare the whole file with a literal;
a row with an element updated in place loses that element's unknown keys alone,
and a row whose unknown value is a 19-digit number keeps its digits.
`TestUpdatesAreSerialAndAbortWhole` runs concurrent increments and reads the exact sum,
and asserts that an undecodable file and a `mutate` error each leave the file byte for byte and no temporary file behind.
