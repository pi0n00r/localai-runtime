# AIgis LocalAI candidate

This versioned recipe builds the reviewed LocalAI source at
`ba52859798b24a65a79952bb060c5c921548d047`. Its backend fetches the
maintained llama.cpp commit `a1798caa4710c4e0a59bdad63f2e8aae69e1b65f`
and applies the exact 126-patch series recorded in `SOURCE.lock` for ROCm 10.1
and `gfx1151`.

The workflow builds on a GitHub-hosted Linux amd64 runner and publishes only
unique candidate tags. It verifies the source, patch hashes, built server,
backend package and OCI index/config identities. The existing v5.2.0 recipe,
tags and AIgis serving image remain unchanged. Live GPU and functional
qualification, and a separately reviewed in-place promotion, are required
before this candidate replaces the serving image.
