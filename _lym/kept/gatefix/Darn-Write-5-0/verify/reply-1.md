Fixed: `farmwire.TestDecodePairing/FieldNames`.
The pinned field lists for `Provision` and `RunRequest` lacked the fields the extra-toolchain change added (`extra_toolchains`, `sends_extra_toolchains`, `extra_dependencies`).
The rows now list them in struct order; committed as `fix: field-name pin lists the extra toolchain and dependency fields`.

The re-run of `lym gate test --gate darn-write` no longer reports it.
It reports other failures that the report does not list and my edit did not cause, so I left them:

- `farmlisten` `TestLeaseOfAFarmOfAnotherProtocolIsRefused`, `TestDownReason/AnotherProtocol` and `TestSocket/ALeaseOfAnotherProtocolIsRefused`:
  the tests expect protocol 8 and different wording, and the code now says protocol 9.
  Not touched, as it is a change of a test's intended assertion.
- `gateslot` `TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld`: waiter ordering mismatch.
- `gatecli` `TestRereadListenerConfig/AReadableFileIsRead` and `/ACommentOnlyMachineFileIsRead`: printed values look equal, so likely an empty-versus-nil slice difference.
