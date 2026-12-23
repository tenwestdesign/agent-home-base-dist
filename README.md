# agent-home-base-dist

Release artifacts only - no source.

This private repository holds the published Agent Home Base releases: each
release's notes (with its `sha256sum` line) and its one
`agent-home-base-<version>.zip` package. Agent sites read their updates here
with a read-only token, so this repository must never hold source code.

Releases are mirrored here from the source repository by its
"Mirror release to dist" workflow (docs/RELEASE-PROCESS.md there). Don't create,
edit or delete releases here by hand except as that document's fallback says.
