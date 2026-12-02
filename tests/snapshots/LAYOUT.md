# Snapshot Fixtures

Keep stable user- or model-visible output in named fixtures such as
`command-help.expected.txt`; the owning test enumerates them. Use focused
assertions for internal shapes, and exclude timestamps, machine paths, and
secrets.

With the first fixture, add a deterministic refresh command to
[the test layout](../LAYOUT.md). Review each refreshed fixture for meaning, not
just passing tests.
