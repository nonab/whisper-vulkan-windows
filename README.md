# whisper.cpp Windows x64 — Vulkan GPU Builds

Automated, reproducible Windows x64 builds of [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) compiled directly from upstream source via GitHub Actions with **Vulkan GPU acceleration** enabled (`-DGGML_VULKAN=ON`) and full multi-variant CPU fallback (`-DGGML_BACKEND_DL=ON -DGGML_CPU_ALL_VARIANTS=ON`).

## Why this repository exists

Official `ggml-org/whisper.cpp` Windows releases ship CPU, OpenBLAS, and NVIDIA CUDA builds, but do not include prebuilt Vulkan binaries for **AMD Radeon** and **Intel Arc / iGPU** graphics (nor vendor-agnostic Vulkan acceleration on NVIDIA).

Every release in this repository is built transparently from official upstream source tags using [.github/workflows/build.yml](.github/workflows/build.yml) — no manual or opaque local uploads.

## Supported Hardware

- **AMD Radeon** (RDNA / RX series / integrated Radeon 740M, 780M, RX 6800S, etc.)
- **Intel** (Arc & integrated graphics with Vulkan drivers)
- **NVIDIA GeForce** (works out of the box via Vulkan without installing the CUDA Toolkit)
- **Any x64 CPU** (automatic fallback via `ggml-cpu-*.dll` variants if no Vulkan device is found)

## Quick Usage

1. Download `whisper-vulkan-bin-x64.zip` from the [Releases](../../releases/latest) page and extract it (e.g. `C:\soft\whisper\`).
2. Download a GGML Whisper model (for example `ggml-small-q5_1.bin` or `ggml-base.bin` from [Hugging Face](https://huggingface.co/ggerganov/whisper.cpp/tree/main)).
3. Run:
   ```cmd
   whisper-cli.exe -m ggml-small-q5_1.bin -l pl -nt -otxt -f audio.wav
   ```

> **Note for some AMD RDNA3 / `KHR_coopmat` drivers:** if a driver throws an exception during matrix cooperative operations, run with `GGML_VK_DISABLE_COOPMAT=1` and/or `-nfa` (`--no-flash-attn`).

## Building Manually

You can also trigger a build for any upstream `ggml-org/whisper.cpp` tag via **Actions -> Build Whisper.cpp Windows Vulkan -> Run workflow**.
