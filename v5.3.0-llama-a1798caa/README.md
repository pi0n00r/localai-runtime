# LocalAI v5.3.0 runtime

This maintained runtime release selects LocalAI source
`ba52859798b24a65a79952bb060c5c921548d047` and llama.cpp backend
`a1798caa4710c4e0a59bdad63f2e8aae69e1b65f` with the 126 patches in
`SOURCE.lock`. The release version is maintained separately from upstream tags.

The release workflow rebuilds the server with the public release version and
assembles it from the locked runtime base. It reuses the exact verified
linux/amd64 backend manifest recorded in the lock, preserving its compiled
ROCm 10.1/gfx1151 payload without importing earlier index attestations.
The original backend build recipe is retained in Git history.

The executable remains `/local-ai`; backend files remain under
`/var/lib/local-ai/backends/llama-cpp`. Public package tags use
`v5.3.0-llama-a1798caa`. Build evidence records the source lock, per-file
checksums, server hash, OCI identities, provenance and SBOM.
