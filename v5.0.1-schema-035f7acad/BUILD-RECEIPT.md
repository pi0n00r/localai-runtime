# LocalAI v5.0.1 schema-corrected build record

- Source: LocalAI v5.0.1 `dd5780aa904d132c784867d37fc713df8d984c8a`.
- Patch SHA-256: `0c386dd09cd31c31a47ccd3e4869ffbfa8e9178640fd022effbe2af18f00f290`.
- Static server SHA-256: `52050459877dc0bdf9a828e79107e6b7511e8d20783bebbeaca4ca736e4db11e`.
- Runtime image ID: `sha256:35f19321225b32cca38e51f5b660054680ee7e8f087b18ee1a89e693d50ea7e3`.
- The image retained the previously published `1e4440518` ROCm backend and
  replaced only the LocalAI server executable.
- All 36 grammar specifications and the OpenAI endpoint package passed.

Consumer-specific production acceptance and recovery evidence are retained in
the access-controlled private release receipt. They are intentionally excluded
from this public build record.

Known boundary: LocalAI may log an invalid-schema grammar error and fall back to
an unconstrained HTTP 200 response. This release preserves the accepted bounds
patch but does not change that upstream fallback.
