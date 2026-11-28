# LocalAI ROCm backend catch-up — release record

Updated 2026-11-28 America/Toronto. The maintained llama.cpp fork is caught up
from `1e44405182af8f404b7454497160a0539653c68c` through upstream
`8e23278c7c36f4429fb237467d50e2935a91e655`. The runtime recipe pins the
reviewed merge source `d14460c1c9b0a64f1f6bb3f1c15f1274d95ccfcf`.

## Caught-up candidate

| Artifact | OCI index | Linux amd64 manifest |
| --- | --- | --- |
| Runtime | `sha256:79873a2dc25af5b4af1b3155cea3ce3b8d6dba02f59be0865e80175d0f1d4b97` | `sha256:5556f0e4843d0d428686bf306f5b19ae2f79833a8eb565fd9ffce118202af4ae` |
| Backend | `sha256:871b34bfbdb656c4e6017401722136c28237a03b0243a8d99abb9944f4127975` | `sha256:ebce4765acf09c04d24ce24eb68f392f1048e8441778ad2497c25113679c6ecc` |

- Source integration: [pi0n00r/llama.cpp PR 11](https://github.com/pi0n00r/llama.cpp/pull/11).
- Runtime recipe: [pi0n00r/localai-runtime PR 3](https://github.com/pi0n00r/localai-runtime/pull/3), build source `751afc4aab7c1b041ea53e277a59b94824c8325f`.
- [Build 46118328730](https://github.com/pi0n00r/localai-runtime/actions/runs/46118328730) completed successfully: exact source preparation, LocalAI server build, ROCm `gfx1151` backend build, runtime publication, label and executable verification, and evidence retention.
- Patched LocalAI server SHA256: `52af33b033928ab91634c7c0f5c0dcd6525919526129ec4533fd023b704d310e`.
- LocalAI source adapter SHA256: `74d35beef6325ee075669557d18df1cf2d06df19a6698c6ec0a0c1402a11c29e`.
- Rebased score patch SHA256: `8ca5d1ce9a01c2adbc2538f9eddd0e62a61c9beadbd1bcf0069f7e9919d6425b`.
- A clean CPU server build at fork head `630a9c076` completed on Sonyhal, and all eight focused prompt-cache/slot tests passed, including LRU misses, live LCP reuse, idle-slot restore and cache-pressure cases.
- Both versioned `v4.12.1-llama-d14460c1c` tags and the two `v4.12.1-llama-latest` aliases independently resolved to the recorded index digests after publication.

This is a digest-addressed build candidate, not a production or LKG promotion.
Production currently runs the separately qualified LocalAI v5.0.1 schema-fixed
server image `local/bajaj-localai:v5.0.1-schema-035f7acad` (image ID
`sha256:35f19321225b32cca38e51f5b660054680ee7e8f087b18ee1a89e693d50ea7e3`)
over the prior `1e4440518` backend. Replacing that backend requires a distinct
v5.0.1 plus `d14460c1c` assembly and inference acceptance; this v4.12.1 image
must not be substituted for the live v5.0.1 services.

## Prior qualified 1e444 release

Updated 2026-11-14 America/Toronto. The original release tag remains anchored
to recipe commit `8087d23c2481ae97f9fbb903cf18592e8e2d57bf`; it has not been
moved. The schema-corrected image was built from recipe commit
`0e16cfe6aab766538c61c9bbf968ee61c89b4b12`.

### Published images at the prior release

| Artifact | OCI index | Linux amd64 manifest |
| --- | --- | --- |
| Runtime | `sha256:66d5bbc27b638d1939266bdb277e8701df3810d18d252eba46ba6a175a49ac9d` | `sha256:1aea6bd7d715fb6c99775f74f2d3aec6ebec4d536420c975e669180997a6fe1d` |
| Backend, reused unchanged | `sha256:43014ef3915e2b7880ab67b262284332bff46c45a1fb5c4b5bca8c059b835418` | `sha256:d00bb88e59e7c2c4c9ca8b4151738bdd47507882f513dc19deaa3b895ea313e9` |

Repositories are `ghcr.io/pi0n00r/localai` and
`ghcr.io/pi0n00r/localai-llama-backend`. The versioned
`v4.12.1-llama-1e4440518` tags still identify this prior release; the floating
`v4.12.1-llama-latest` aliases now identify the caught-up candidate above. Use
the recorded digest when restoring a particular image.

### Source and successful build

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

### Deployment and acceptance boundary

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

### Original build retained as history

[Build 43502566538](https://github.com/pi0n00r/localai-runtime/actions/runs/43502566538)
produced runtime index
`sha256:9523a0f92e8620c534b193f2edc9bf0966c54c47302fe11400731c143ed50bf4`
(amd64 manifest
`sha256:945731ff9f82c290128b6fdbde8b7c96c94cc0d34aa93e5d3cefd6fd4435c66a`).
Its original reconstruction archive remains unchanged historical evidence.
Use the schema-corrected source/manifest/deployment kit for the current worker;
do not infer current runtime identity from the original archive or Git tag alone.
