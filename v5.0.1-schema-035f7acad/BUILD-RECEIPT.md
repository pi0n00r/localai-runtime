# AIgis production receipt — 2026-11-28 Toronto

The detailed release receipt and frozen patch/Dockerfile are in Gary's
Nextcloud `Documents/Projects/LocalAI/releases/release-v5.0.1-schema-20261128/`.
The release folder is <https://hub.bajaj.com/index.php/f/3821673>.

- Source: LocalAI v5.0.1 `dd5780aa904d132c784867d37fc713df8d984c8a`.
- Patch SHA-256: `0c386dd09cd31c31a47ccd3e4869ffbfa8e9178640fd022effbe2af18f00f290`.
- Static server SHA-256: `52050459877dc0bdf9a828e79107e6b7511e8d20783bebbeaca4ca736e4db11e`.
- Runtime image ID: `sha256:35f19321225b32cca38e51f5b660054680ee7e8f087b18ee1a89e693d50ea7e3`. Its 20-layer base prefix is exactly the previously accepted `pi0n00r/llama.cpp` ROCm runtime; only the server binary layer was added.
- AIgis VM135 snapshots: `pre-localai-schema-v5-20261128-0058` and `pre-schema-cutover-20261128-0101`. The scheduled VM backup finished successfully before these snapshots.
- Grammar specs: 36/36 pass; OpenAI endpoint package passes. Isolated and live `gemma4-vision` worker, plus router proxy, returned bounds-valid JSON. Production vision returned `Red` for a generated red image. Both live services are healthy and report `v5.0.1-schema-035f7acad` over LAN IPv4/ULA.
- Saved Compose preimage: `/opt/localai/upgrade-v5.0.1/compose.gemma4-vision.yaml.pre-schema-v5`, SHA-256 `3be69502561b533381e45ea176711fdacb2df7d5d1f928c1e03053fe2b009762`. Accepted Compose SHA-256: `9b694557699d5579512255d705fda557cc1f06eac0b4d0bff85980156f47a677`.

Limits: no natural visitor or full retained arrival/departure classifier replay
was claimed. Invalid-schema endpoint fallback and the small 38 GB `/var`
partition remain separate follow-up concerns. The `gemma4-aimee` router alias
is an Aisha cloud-proxy route, not the AIgis vision worker, and one long-prompt
trial exhausted its output budget.
