# LocalAI v4.12.1 with maintained llama.cpp

This recipe produces a Linux amd64 LocalAI image with the maintained
`pi0n00r/llama.cpp` backend installed as a system backend.

`latest` is resolved once at preparation time. `SOURCE.lock` records the exact
LocalAI source, upstream runtime image, llama.cpp source, ROCm base, gRPC builder,
platform, and GPU target used by the build. The floating source branch is never
consulted during the build.

LocalAI v4.12.1 carries a score-task patch for its llama.cpp backend. Current
llama.cpp changed the checkpoint container and renamed the logits predicate, so
this recipe installs the source-equivalent rebased patch recorded in
`SOURCE.lock`. The patch is hash-checked before the backend build; it is not a
runtime modification.

The old LocalAI TTS patch is also hash-checked and then removed. Its feature set
is native in the pinned llama.cpp ancestry through commit `5c0b49a23`; applying
the pre-upstream patch again would reverse or duplicate that implementation.
The backend compile remains the joined compatibility gate for LocalAI's gRPC
wrapper and these native llama.cpp APIs.

The source patch adapts LocalAI's text-only rerank call to llama.cpp's current
multimodal signature by passing explicit empty query/document media collections,
and passes the projector's actual audio capability into decision parsing. It
does not add media to the gRPC contract or change rerank request semantics.

It also includes llama.cpp's split realtime and slot-scheduler implementations
in LocalAI's guarded single-translation-unit gRPC build, matching the existing
handling for the upstream chat, schema, stream, and decision modules.

The runtime replaces the upstream v4.12.1 server executable with a source-built
v4.12.1 binary carrying the reviewed JSON Schema bounds fix from
`pi0n00r/LocalAI`. This preserves `minLength`, `maxLength`, `minItems`, and
`maxItems` when LocalAI converts strict response schemas to GBNF. The exact
commit, patch hash, and upstream pull request are recorded in `SOURCE.lock`.

Published tags:

- `ghcr.io/pi0n00r/localai:v4.12.1-llama-d14460c1c`
- `ghcr.io/pi0n00r/localai:v4.12.1-llama-latest`

Both tags are mutable aliases. The schema correction advanced them beyond the
original release receipt; [BUILD-RECEIPT.md](BUILD-RECEIPT.md) records the current
image, exact build, original tag anchor and deployment boundary. Restore by the
recorded digest; a tag change does not automatically update production.

The image targets ROCm 7.2.1 and `gfx1151`. The backend lives at
`/var/lib/local-ai/backends/llama-cpp`, leaving `/backends` available for
operator-managed backends. User-installed backends retain LocalAI's normal
precedence over the embedded system backend.

The prior `1e4440518` AIgis visitor deployment and its inference-only acceptance
are preserved in [BUILD-RECEIPT.md](BUILD-RECEIPT.md). The caught-up candidate is
not deployed: production now runs a separately qualified LocalAI v5.0.1 server,
so a v5.0.1 plus caught-up-backend assembly must pass its own consumer tests.
Neither this build nor the prior acceptance qualifies unrelated consumers,
CPU/offline installation, clean-machine inference or LKG promotion.
