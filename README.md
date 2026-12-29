# MAAL LM

MAAL LM v1.0.8 (`com.maal.lm`) — a renamed fork of
[PrivateLM](https://github.com/orailnoor/cross-platform-llm-client) (MIT),
with all original features/settings kept, plus fixes:

- Default Performance mode = CPU safe (Adreno Vulkan corrupts Gemma output)
- NVIDIA cloud: probes models, shows account-working models first,
  Bengali explanation on 404 instead of raw JSON
- Auto-update check off by default

This repo holds the patch (`maal-lm.patch`) against upstream commit
`8a5f3b0` and a GitHub Actions workflow that clones upstream, applies the
patch, initializes submodules (stable-diffusion.cpp), and builds the
arm64 release APK. Full source is upstream; snapshot push limits
(2,000 files / 16 MiB) prevent pushing the whole tree via the connector.

No API keys or secrets are included. APK is debug-signed for personal use.
