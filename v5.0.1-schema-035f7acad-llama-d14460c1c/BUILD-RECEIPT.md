# LocalAI v5.0.1 plus caught-up ROCm backend build receipt

The exact recipe passed its public build and image-verification gate. This is a
build receipt, not a production-deployment claim.

- LocalAI: `dd5780aa904d132c784867d37fc713df8d984c8a` (`v5.0.1`).
- Schema patch: `0c386dd09cd31c31a47ccd3e4869ffbfa8e9178640fd022effbe2af18f00f290`.
- Runtime base OCI index: `sha256:79873a2dc25af5b4af1b3155cea3ce3b8d6dba02f59be0865e80175d0f1d4b97`.
- llama.cpp merge source: `d14460c1c9b0a64f1f6bb3f1c15f1274d95ccfcf`.
- Target: Linux amd64, ROCm 7.2.1, `gfx1151`.
- Build recipe commit: `422c5f6993ce0eff9e30a04a297607c8661e1cc8`.
- Build run: <https://github.com/pi0n00r/localai-runtime/actions/runs/46126418881>.
- Patched LocalAI server SHA-256: `c1ceb81b800846d921b204af58047963231ce0dac66da22bb381b1d732f029ed`.
- Runtime OCI index: `sha256:5ff550d86ab8d30467cde65c9cb0a8c5a3abe30baeac24d30af27b990d0607ea`.
- Linux amd64 manifest: `sha256:7b19d4eb49a50ab3c7497562c6bf1151d82a9a8c08088d89a2eead1bfb34b1c4`.

The workflow applied the maintained patch without fuzz, passed the grammar and
OpenAI endpoint packages, built the static server, published the image with
provenance and SBOM attestations, pulled the immutable result, checked all
source labels and executable paths, and verified the reported release version.

The upstream invalid-schema fallback remains unchanged: a grammar-construction
error may fall back to an unconstrained response. Downstream validation remains
part of the deployment contract.
