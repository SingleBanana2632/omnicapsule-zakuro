# OmniCapsule fork of zakuro

This fork builds the 3DS bundle for the OmniCapsule launcher: the `zakuro` runtime and the `3dsrecomp`
recompiler (from `omnicapsule-3dsrecomp`), released together for Windows x64 and Linux x64.

- Upstream: [fearkov/zakuro](https://github.com/fearkov/zakuro).
- `main` mirrors upstream and only ever fast-forwards. `omnicapsule` (the default branch) is `main` plus
  our release workflow and our own fix commits.
- Every push to `omnicapsule` (and every manual run, which the sync job uses when only `3dsrecomp` moved)
  builds a release tagged `build-<zakuro sha7>-<3dsrecomp sha7>`.
- Packages contain no game data: the CI fails if an archive holds `.nds .srl .gba .sav .3ds .cxi .cci .cia`
  files. Games are prepared on your machine from your own dumps.
- Upstream `release.yml` stays disabled here; upstream `ci.yml` stays enabled as a test signal.
- Synced with upstream by the `omnicapsule-engines` repo. Fixes we write here should be offered upstream.
