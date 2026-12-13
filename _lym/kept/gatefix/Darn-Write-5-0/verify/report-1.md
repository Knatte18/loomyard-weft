The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/archive-tag-origin-expiry/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/fabricengine.TestEngineTests_StayWithinTheBuilderCallCap:
internal/fabricengine/builderbudget_test.go:23: internal/fabricengine's tests make 68 fixture builder calls, over the cap of 66; heaviest files: internal/fabricengine/broadmerge_test.go (32), internal/fabricengine/broadrig_test.go (16), internal/fabricengine/broadsync_test.go (7), internal/fabri...

github.com/Knatte18/loomyard/internal/gitrepo.TestDeleteRemoteTagsLeased/each_tag_in_one_call_is_answered_its_own_outcome:
internal/gitrepo/tagdelete_integration_test.go:56: origin's tags after the call = "a83a05f43959943637fb6a2a8e7987ebd63c0e95\trefs/lym/tags/b"; want it to hold "a83a05f43959943637fb6a2a8e7987ebd63c0e95\trefs/lym/tags/b\n"

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
