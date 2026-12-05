# LocalAI v5.2.0 with maintained llama.cpp for gfx1151

This recipe builds the LocalAI v5.2.0 server from the maintained
`pi0n00r/LocalAI` source and replaces its llama.cpp backend with an exact,
ROCm 10.1 `gfx1151` build.

The llama.cpp compatibility commit starts from LocalAI's expected upstream pin,
adds the maintained gfx1151 host-access correction, and receives LocalAI's full
patch stack during the backend build. The final patch in that stack isolates a
cold LRU slot from an unrelated prior prompt while retaining verified prefix
reuse.

The runtime and backend are published separately with provenance and SBOM
attestations. Deployment must use the immutable digests retained by the build
evidence, not a floating tag. Retain the currently accepted runtime image as the
rollback until model load, structured output, and representative inference have
passed on the target GPU.

## Build identity

- LocalAI source: `ee1ba659200d4dbb0a341111d15146348b75884b`
- llama.cpp source: `47210b31834a5af36d5a576d48e6f6f0291b5f08`
- GPU target: `gfx1151`
- ROCm: `10.1`
- Runtime base: official LocalAI `v5.2.0-gpu-hipblas`, pinned by digest

The GitHub Actions workflow verifies source pins, applies the complete llama.cpp
patch stack, runs focused LocalAI tests, builds the static server and ROCm
backend, and verifies the published image labels and executable paths.
