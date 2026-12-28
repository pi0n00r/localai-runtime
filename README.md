# LocalAI runtime images

This repository contains versioned recipes and source locks for Linux amd64
LocalAI images with the maintained `pi0n00r/llama.cpp` backend. Each recipe
pins its LocalAI source, backend source and patches, runtime base, builder,
ROCm version, and GPU target. Published images are addressed by OCI digest;
promotion to a serving system is a separate qualification step.

## Current published recipe

The [v5.2.0 recipe](v5.2.0-llama-47210b318/README.md) targets ROCm 10.1 and
`gfx1151`. Its [source lock](v5.2.0-llama-47210b318/SOURCE.lock) records
LocalAI `ee1ba659`, llama.cpp `47210b318`, and the published runtime image:

`ghcr.io/pi0n00r/localai:v5.2.0-llama-47210b318@sha256:e5f571a7a2aff3a36e5ad90d559042ec432b6d8c2ca432a827b6942d1d5f1178`

Earlier v4.12.1 and v5.0.1 recipes remain available in their versioned
directories for reconstruction.

## Next release

The [v5.3.0 recipe](v5.3.0-llama-a1798caa/README.md) selects LocalAI
`ba528597` and its matched `a1798caa` backend with 126 patches. Source
changes are merged; the server and ROCm backend passed their build checks.
This recipe prepares the versioned replacement package for final verification.

The [source lock](v5.3.0-llama-a1798caa/SOURCE.lock) preserves exact inputs.
Packages retain the established LocalAI executable and backend paths.
