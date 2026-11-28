# LocalAI v5.0.1 with schema bounds and caught-up ROCm backend

This recipe preserves the accepted LocalAI v5.0.1 server and maintained JSON
Schema bounds correction while replacing the embedded `pi0n00r/llama.cpp`
ROCm backend at `1e4440518` with reviewed merge source `d14460c1c`.

The runtime base is pinned by OCI digest and targets Linux amd64, ROCm 7.2.1,
and `gfx1151`. The final image replaces only `/local-ai`; backend files and
runtime libraries come from the caught-up digest-addressed base.

## Rebuild

Use the exact sources in `SOURCE.lock` on a non-production amd64 builder:

```sh
git clone --branch v5.0.1 https://github.com/mudler/LocalAI.git source
cd source
test "$(git rev-parse HEAD)" = dd5780aa904d132c784867d37fc713df8d984c8a
sha256sum -c ../patch.sha256
git apply --check ../localai-json-schema-bounds.patch
git apply ../localai-json-schema-bounds.patch
make protogen-go
CGO_ENABLED=0 go test -tags=nosqlite,purego_utp \
  ./pkg/functions/grammars ./core/http/endpoints/openai
CGO_ENABLED=0 make build \
  BINARY_NAME=local-ai-static \
  VERSION=v5.0.1-schema-035f7acad-llama-d14460c1c \
  LOCALAI_MODEL_SOURCE=library \
  LOCALAI_BACKEND_SOURCE=library
```

Rename the resulting binary to `local-ai`, then build `Dockerfile.runtime`
with the exact base digest from `SOURCE.lock`. Do not substitute a floating
tag. Verify the image labels, `/local-ai --version`, and the executable
llama.cpp backend before deployment.

The accepted public build is:

```text
ghcr.io/pi0n00r/localai:v5.0.1-schema-035f7acad-llama-d14460c1c
sha256:5ff550d86ab8d30467cde65c9cb0a8c5a3abe30baeac24d30af27b990d0607ea
```

Use the tag and digest together, or the digest directly. The digest is the
release identity; the floating compatibility tag is not.

The schema patch generates bounded GBNF but does not enforce `uniqueItems`.
LocalAI's existing invalid-schema fallback is unchanged; retain the downstream
validator.
