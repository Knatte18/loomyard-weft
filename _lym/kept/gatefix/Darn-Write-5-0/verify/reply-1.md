Fixed `internal/farmwire.TestDecodePairing/FieldNames`:
the pinned `RunResult` field names lacked `crash_reports,omitempty`, the field 19e53aa11 added.
The name is now in the list, committed as `fix: pin the run result's crash_reports field name`.

`lym gate test --gate darn-write` then exited 0, and no listed failure is left.
