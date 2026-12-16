# Card 5 — module-records

**Create:**
- `plan:lymnet/internal/records#ReadJSON` -> `func ReadJSON[T any](path, lockPath string) (T, bool, error)`
- `plan:lymnet/internal/records#WriteJSON` -> `func WriteJSON[T any](path, lockPath string, v T) error`
- `plan:lymnet/internal/records#UpdateJSON` -> `func UpdateJSON[T any](path, lockPath string, mutate func(cur T, found bool) (T, error)) error`
- `plan:lymnet/internal/records#WriteFile` -> `func WriteFile(path string, data []byte, mode os.FileMode) error`
- `plan:lymnet/internal/records#readUnlocked` -> `func readUnlocked[T any](path string) (T, bool, error)`
- `plan:lymnet/internal/records#writeUnlocked` -> `func writeUnlocked[T any](path string, v T) error`
- `plan:lymnet/internal/records#acquireForWrite` -> `func acquireForWrite(path, lockPath string) (*filelock.Lock, error)`
- `plan:lymnet/internal/records#jsonMember` -> `type jsonMember struct`
- `plan:lymnet/internal/records#fieldSet` -> `type fieldSet struct`
- `plan:lymnet/internal/records#fieldSet.lookup` -> `func (declared fieldSet) lookup(key string) (reflect.Type, bool)`
- `plan:lymnet/internal/records#keepUnknown` -> `func keepUnknown(t reflect.Type, oldRaw, newRaw []byte) []byte`
- `plan:lymnet/internal/records#isOpaque` -> `func isOpaque(t reflect.Type) bool`
- `plan:lymnet/internal/records#keepUnknownInStruct` -> `func keepUnknownInStruct(t reflect.Type, oldRaw, newRaw []byte) []byte`
- `plan:lymnet/internal/records#keepUnknownInMap` -> `func keepUnknownInMap(t reflect.Type, oldRaw, newRaw []byte) []byte`
- `plan:lymnet/internal/records#keepUnknownInList` -> `func keepUnknownInList(t reflect.Type, oldRaw, newRaw []byte) []byte`
- `plan:lymnet/internal/records#pairOldElement` -> `func pairOldElement(t reflect.Type, oldElements [][]byte, paired []bool, preferred int, newElement []byte) (int, bool)`
- `plan:lymnet/internal/records#encodesAs` -> `func encodesAs(t reflect.Type, oldRaw, newRaw []byte) bool`
- `plan:lymnet/internal/records#declaredFields` -> `func declaredFields(t reflect.Type) fieldSet`
- `plan:lymnet/internal/records#lastValueByKey` -> `func lastValueByKey(members []jsonMember) map[string][]byte`
- `plan:lymnet/internal/records#objectMembers` -> `func objectMembers(raw []byte) ([]jsonMember, bool)`
- `plan:lymnet/internal/records#arrayElements` -> `func arrayElements(raw []byte) ([][]byte, bool)`
- `plan:lymnet/internal/records#encodeObject` -> `func encodeObject(members []jsonMember) []byte`
- `plan:lymnet/internal/records#encodeArray` -> `func encodeArray(elements [][]byte) []byte`
- `plan:lymnet/internal/records_test#TestMain` -> `func TestMain(m *testing.M)`
- `plan:lymnet/internal/records_test#TestARewriteKeepsTheKeysItDoesNotKnow` -> `func TestARewriteKeepsTheKeysItDoesNotKnow(t *testing.T)`
- `plan:lymnet/internal/records_test#TestUpdatesAreSerialAndAbortWhole` -> `func TestUpdatesAreSerialAndAbortWhole(t *testing.T)`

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
