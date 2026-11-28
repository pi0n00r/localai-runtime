# LocalAI v5.0.1 server with schema bounds; pinned ROCm backend

This recipe updates only the LocalAI server. The runtime base holds the
`pi0n00r/llama.cpp` ROCm backend at commit `1e4440518`; NC's later fork catch-up
is a separate release. The current upstream v5.0.1 server omits the maintained
`minLength`, `maxLength`, `minItems`, and `maxItems` grammar correction. The patch
here applies without fuzz to upstream commit `dd5780aa` and keeps the existing
36 grammar specs passing.

Rebuild using the exact sources in `SOURCE.lock` on a non-production amd64
builder with Go and the upstream Makefile's frontend/protobuf prerequisites:

```sh
git clone --branch v5.0.1 https://github.com/mudler/LocalAI.git source
cd source
test "$(git rev-parse HEAD)" = dd5780aa904d132c784867d37fc713df8d984c8a
sha256sum -c ../patch.sha256
git apply --check ../localai-json-schema-bounds.patch
git apply ../localai-json-schema-bounds.patch
make protogen-go
CGO_ENABLED=0 go test -tags=nosqlite,purego_utp ./pkg/functions/grammars ./core/http/endpoints/openai
CGO_ENABLED=0 make build BINARY_NAME=local-ai-static VERSION=v5.0.1-schema-035f7acad LOCALAI_MODEL_SOURCE=library LOCALAI_BACKEND_SOURCE=library
sha256sum local-ai-static
```

`patch.sha256` contains the frozen patch hash. Build `Dockerfile.runtime` with
the resulting binary renamed `local-ai` as its only build-context file. Pin
the base digest; do not pull a mutable tag. A reproduced build may have a
different binary SHA because Go build metadata, toolchain or dependency
resolution changed; investigate that difference before deployment. The
recorded production binary and image identities are in `SOURCE.lock` and
`BUILD-RECEIPT.md`.

The schema patch generates bounded GBNF. It does not enforce JSON Schema
`uniqueItems`. LocalAI's existing chat handler logs an invalid-schema grammar
error and may answer HTTP 200 without that grammar; its fail-open handling is
not corrected by this release. Keep the downstream validator.
