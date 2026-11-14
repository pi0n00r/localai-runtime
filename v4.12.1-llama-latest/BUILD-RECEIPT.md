# LocalAI v4.12.1 / llama.cpp 1e4440518 — reconciled release record

Updated 2026-11-14 America/Toronto. The runtime tag now selects the reviewed
JSON Schema bounds correction. The original release tag remains anchored to
recipe commit `8087d23c2481ae97f9fbb903cf18592e8e2d57bf`; it has not been moved.
The corrected image was built from recipe commit
`0e16cfe6aab766538c61c9bbf968ee61c89b4b12`.

## Current published images

| Artifact | OCI index | Linux amd64 manifest |
| --- | --- | --- |
| Runtime | `sha256:66d5bbc27b638d1939266bdb277e8701df3810d18d252eba46ba6a175a49ac9d` | `sha256:1aea6bd7d715fb6c99775f74f2d3aec6ebec4d536420c975e669180997a6fe1d` |
| Backend, reused unchanged | `sha256:43014ef3915e2b7880ab67b262284332bff46c45a1fb5c4b5bca8c059b835418` | `sha256:d00bb88e59e7c2c4c9ca8b4151738bdd47507882f513dc19deaa3b895ea313e9` |

Repositories are `ghcr.io/pi0n00r/localai` and
`ghcr.io/pi0n00r/localai-llama-backend`. Their
`v4.12.1-llama-1e4440518` and `v4.12.1-llama-latest` tags are mutable aliases.
Use the recorded digest when restoring a particular image.

## Source and successful build

- LocalAI base: `ec9274027eadd552d56f2c6c1fe86cd9216a991a` (v4.12.1).
- LocalAI schema correction: `035f7acadf4d98ee78d04c6e01a88fb2c98c0cb9`.
- Maintained llama.cpp: `1e44405182af8f404b7454497160a0539653c68c`.
- Target: Linux amd64, ROCm 7.2.1, gfx1151.
- [Corrected build 43542342148](https://github.com/pi0n00r/localai-runtime/actions/runs/43542342148):
  success; recipe `0e16cfe`; verified source labels, embedded backend and server executable.
- Patched server SHA256: `52af33b033928ab91634c7c0f5c0dcd6525919526129ec4533fd023b704d310e`.
- [Upstream correction](https://github.com/mudler/LocalAI/pull/13222):
  preserves string/array length bounds during JSON Schema-to-GBNF conversion.

The backend digest did not change because the correction was in LocalAI's server.
The successful build reused that exact qualified backend. The later runtime
digest is therefore tied to source, build and verification.

## Deployment and acceptance boundary

The November 13 AIgis production receipt records the corrected Gemma4-Vision
worker on AIden VM135 and the original runtime retained by the port-8080 router.
The saved Compose selects the corrected image for both services on a subsequent
recreation; saved intent and that recorded running-router image are distinct.

On November 14, the live visitor endpoint reports
`v4.12.1-schema-035f7acad`, readiness returns 200 and the catalog advertises
`gemma4-vision`. Its saved worker Compose and model YAML exactly match the
November 13 production receipt hashes.

Focused verification recorded 36 grammar tests, the OpenAI endpoint package,
and 50 AIgis tests passing. Retained arrival/departure inputs completed normally
at about 9.9/9.2 seconds with 145/119 completion tokens, without repetition or
truncation. Those checks performed inference only: no announcement, event replay
or LKG promotion is claimed. Full-context, unrelated tool workflows and other
hardware are not newly qualified by these checks.

The worker uses numeric GPU groups 44/992, one slot, four threads, 262144
context, F16 KV, 560 image tokens and batch/microbatch 1024.
Private deployment evidence and recovery material remain in the canonical
LocalAI project; source-owned restoration files are in
`bajaj/crustacea/deploy/bajaj/inference/gemma4-vision-aiden`.

CPU-specific builds, offline installation bundles and clean-machine inference
remain **unverified**. A source reconstruction package is not an offline runtime
bundle, and successful CI assembly is not a clean-machine inference test.

## Original build retained as history

[Build 43502566538](https://github.com/pi0n00r/localai-runtime/actions/runs/43502566538)
produced runtime index
`sha256:9523a0f92e8620c534b193f2edc9bf0966c54c47302fe11400731c143ed50bf4`
(amd64 manifest
`sha256:945731ff9f82c290128b6fdbde8b7c96c94cc0d34aa93e5d3cefd6fd4435c66a`).
Its original reconstruction archive remains unchanged historical evidence.
Use the schema-corrected source/manifest/deployment kit for the current worker;
do not infer current runtime identity from the original archive or Git tag alone.
