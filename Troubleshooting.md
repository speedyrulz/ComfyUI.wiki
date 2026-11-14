# Troubleshooting

Common problems, grouped by area. If an error mentions a fork feature, also check [Fork Changes](Fork-Changes): it may already be fixed in a newer commit.

## Installation

| Problem | Fix |
|---|---|
| `Torch not compiled with CUDA enabled` | A CPU-only PyTorch got installed. `pip uninstall torch`, then install it again with the command for your GPU on [Installation](Installation#manual-install). |
| The Windows portable build won't extract | Right-click the file → Properties → Unblock, then extract with 7-Zip. |
| The Windows portable build won't start on NVIDIA | Update the NVIDIA driver. The standard build needs one that supports CUDA 13.0; for 10 series and older, use the CUDA 12.6 portable. |
| A custom node's dependencies fail to install | Try Python 3.12 instead of 3.13 or 3.14. |
| Old PyTorch | Versions older than about six months miss optimizations and some features. Update to the latest major version. |

## AMD

| Problem | Fix |
|---|---|
| The GPU isn't supported by ROCm | Try `HSA_OVERRIDE_GFX_VERSION=10.3.0` (RDNA 2 and older) or `11.0.0` (RDNA 3). See [Running and Configuration](Running-and-Configuration#amd-gpus). |
| Slow | Try `PYTORCH_TUNABLEOP_ENABLED=1`; the first run is very slow while it tunes. |

## Memory

| Problem | Fix |
|---|---|
| `CUDA error: out of memory` during a weight copy under WSL2, while the GPU still has free VRAM | The pinned-memory budget was too high for the Windows driver. The fork uses the Windows budget under WSL2 ([7b881dc](https://github.com/speedyrulz/ComfyUI/commit/7b881dcba)); update. As a workaround, `--disable-pinned-memory`. |
| `illegal memory access` with MultiGPU CFG split | Fixed by the multi-GPU pin locking in [7b881dc](https://github.com/speedyrulz/ComfyUI/commit/7b881dcba). |
| `RuntimeError: dictionary changed size during iteration` with three or more GPUs | Fixed in [2757636](https://github.com/speedyrulz/ComfyUI/commit/275763681). |
| ComfyUI uses the wrong GPU | PyTorch may number GPUs differently from `nvidia-smi`. Check the device names in the startup log, then use `--cuda-device` or `--default-device`. See [Pinned Memory and Multi-GPU](Pinned-Memory-and-Multi-GPU#related-launch-options). |
| Out of memory with a model larger than VRAM | Make sure dynamic VRAM is on (the default on NVIDIA; don't pass `--highvram` or `--gpu-only`). Use `--vram-headroom` if other programs need VRAM. |

## PAN 2

| Problem | Fix |
|---|---|
| Braces or `\|` vanish from the prompt, or `<\|Subject1\|>` becomes `Subject1` | The prompt went through CLIP Text Encode (Prompt), whose box applies dynamic prompts. Use **PAN 2 Text Encode**. |
| `mat1 and mat2 must have the same dtype` with a bf16 checkpoint | Fixed in [3c66256](https://github.com/speedyrulz/ComfyUI/commit/3c6625611). |
| `PAN 2 Mem Eff Sage Attention needs the sageattention package.` | Install `sageattention` ([Installation](Installation#optional-extras-for-the-forks-features)). |
| Spectrum doesn't speed anything up | Check the log line `PAN 2 Spectrum: N steps, X ran the model, Y forecast`. With few steps, a long warm-up or samplers that call the model more than once per step, little gets forecast. See [PAN 2 Speed and Memory](PAN-2-Speed-and-Memory#sampler-compatibility). |
| System RAM fills up during a Spectrum run on a long clip | The kept states are `tokens × 8 KB` each, up to 10 per prompt. Use fewer frames, CFG 1, or `history` set to GPU for short clips. They are freed when the run ends. |
| More problems with PAN 2 | See the [PAN 2 troubleshooting table](PAN-2#troubleshooting). |

## LoRAs, saving and VAEs

| Problem | Fix |
|---|---|
| OFT or BOFT LoRA fails with `expected m1 and m2 to have the same dtype` on a bf16 or fp16 model | Fixed in [b60adb0](https://github.com/speedyrulz/ComfyUI/commit/b60adb0b9). |
| Saving an int8-quantized model fails with `Only Tensors of floating point and complex dtype can require gradients` | Fixed in [af0e7f3](https://github.com/speedyrulz/ComfyUI/commit/af0e7f362). |
| A diffusers Wan 2.1 VAE fails with `KeyError: ('encoder', '0')` | Fixed in [743a13a](https://github.com/speedyrulz/ComfyUI/commit/743a13ac9); the converter now only handles diffusers Wan 2.2 VAEs. For Wan 2.1, use the original-format VAE file. |

## Prompts

| Problem | Fix |
|---|---|
| Parentheses in a prompt disappear | `( )` means emphasis for CLIP-style encoders. Escape literal ones as `\(` and `\)`. See [Using ComfyUI](Using-ComfyUI#prompt-weighting). |
| `{` `}` or `\|` disappear | Dynamic prompts. Escape them as `\{` and `\}`, or use a node with dynamic prompts off. |
| `warning, embedding:NAME does not exist` | Put the embedding file in `models/embeddings` and check the name. |
