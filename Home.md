# speedyrulz/ComfyUI

This is a fork of [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI). It follows upstream `master` closely and is merged with it regularly, so it has every upstream model, node and fix. On top of that it carries a small set of changes:

- **PAN 2 support**: text-to-video and image-to-video with the PAN 2 model from IFM, plus two speed-ups for it (Spectrum step forecasting and a memory-efficient Sage attention node).
- **Faster Qwen-Image 2.1 prompt encoding**: the reference images are encoded once and shared by the positive and the negative prompt.
- **Pinned memory fixes for WSL2 and multiple GPUs**: a correct pinned-memory budget under WSL2, and locking so two GPUs can stream weights at the same time.
- **Bug fixes** that are not upstream yet (OFT/BOFT with bf16 weights, saving int8-quantized models, and more).

If you don't use any of these, upstream ComfyUI behaves the same. The full list, with reasons and commits, is on [Fork Changes](Fork-Changes).

## Getting started

| Page | What's on it |
|---|---|
| [Installation](Installation) | Installing this fork or upstream ComfyUI on Windows, Linux and macOS, for NVIDIA, AMD, Intel, Apple and other hardware |
| [Running and Configuration](Running-and-Configuration) | Launching, useful command-line flags, ComfyUI-Manager, previews, TLS, frontend versions, model paths |
| [Using ComfyUI](Using-ComfyUI) | How graph execution works, prompt weighting, dynamic prompts, embeddings |
| [Keyboard Shortcuts](Keyboard-Shortcuts) | Every canvas and queue shortcut |
| [Troubleshooting](Troubleshooting) | Common errors and what to do about them |

## Fork features

| Page | What's on it |
|---|---|
| [Fork Changes](Fork-Changes) | Every difference from upstream, grouped by area, with commits |
| [PAN 2](PAN-2) | Model files, loaders, the PAN 2 nodes, prompt format, a text-to-video and an image-to-video workflow |
| [PAN 2 Speed and Memory](PAN-2-Speed-and-Memory) | Spectrum step forecasting, Mem Eff Sage Attention, the built-in optimizations, measured timings |
| [Qwen-Image 2.1 Prompt Encoding](Qwen-Image-Prompt-Encoding) | How the reference images are shared between the two prompts, and when sharing is skipped |
| [Pinned Memory and Multi-GPU](Pinned-Memory-and-Multi-GPU) | The WSL2 pinned-memory budget and the multi-GPU locking |

## Project

| Page | What's on it |
|---|---|
| [Maintaining the Fork](Maintaining-the-Fork) | Syncing with upstream, the branch and PR workflow, tests, which files are fork-only |
| [Upstream Project](Upstream-Project) | Upstream's release process, frontend development, support channels |

Upstream's own documentation is at [docs.comfy.org](https://docs.comfy.org), and its example workflows are at [comfy.org/workflows](https://comfy.org/workflows).
