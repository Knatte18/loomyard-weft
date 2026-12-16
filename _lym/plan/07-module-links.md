# Card 7 — module-links

**Create:**
- `plan:lymnet/internal/links#Create` -> `func Create(link, target string) error`
- `plan:lymnet/internal/links#Copy` -> `func Copy(source, link string) error`
- `plan:lymnet/internal/links_test#TestMain` -> `func TestMain(m *testing.M)`
- `plan:lymnet/internal/links_test#TestLinks` -> `func TestLinks(t *testing.T)`

**After:**
- `4-module-test-main`

**Intent:** Package `links` is the module's owner of filesystem links.

`Create` makes a symbolic link at link naming target.
It makes the missing parent directories and refuses a path that already holds anything, as `fslink.CreateFileLink` does;
the error names the path and says to remove what is there first.
`Copy` makes link a symbolic link with the raw text of the link at source,
without reading what that text names, which is what the plugin mirror needs.
Both return the platform's own error on Windows, where a symbolic link needs a privilege;
the package comment says the module has no junction form, since only its Linux farm side links directories.

`TestLinks` is `tier0` and adds under 1 second to one `tier0` run.
It asserts that `Create` makes the parents and that a path already holding a file is refused with the file kept,
and that `Copy` keeps a relative and a dangling link text as they are.

`Create`'s first caller is the farm layer's part.
