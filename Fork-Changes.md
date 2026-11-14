# Fork Changes

Everything in this fork that is not in upstream [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI), grouped by area. Each entry gives what changed, why, and the commit. To see the current difference yourself:

```bash
git fetch upstream
git log --no-merges --oneline upstream/master..origin/master
```

## Summary

| Area | Change | Commit | PR |
|---|---|---|---|
| PAN 2 | Text-to-video and image-to-video support | [56e973a](https://github.com/speedyrulz/ComfyUI/commit/56e973a4e) | [#1](https://github.com/speedyrulz/ComfyUI/pull/1) |
| PAN 2 | PAN 2 Text Encode node (prompt kept as written) | [ff7e91c](https://github.com/speedyrulz/ComfyUI/commit/ff7e91c4a) | [#1](https://github.com/speedyrulz/ComfyUI/pull/1) |
| PAN 2 | Float32 steps run over slices of the token axis | [62a8885](https://github.com/speedyrulz/ComfyUI/commit/62a8885b1) | [#1](https://github.com/speedyrulz/ComfyUI/pull/1) |
| PAN 2 | PAN 2 Spectrum (step forecasting) node | [469e64b](https://github.com/speedyrulz/ComfyUI/commit/469e64b43) | [#1](https://github.com/speedyrulz/ComfyUI/pull/1) |
| PAN 2 | PAN 2 Mem Eff Sage Attention node, sliced feed-forward | [aec3aaa](https://github.com/speedyrulz/ComfyUI/commit/aec3aaabd) | [#2](https://github.com/speedyrulz/ComfyUI/pull/2) |
| PAN 2 | Bf16 checkpoints work with dynamic VRAM off | [3c66256](https://github.com/speedyrulz/ComfyUI/commit/3c6625611) | [#5](https://github.com/speedyrulz/ComfyUI/pull/5) |
| PAN 2 | Spectrum history scoped to one sampling run | [bdca17b](https://github.com/speedyrulz/ComfyUI/commit/bdca17b4f) | [#5](https://github.com/speedyrulz/ComfyUI/pull/5) |
| PAN 2 | Fused RMSNorm + RoPE kernel in attention | [bd23614](https://github.com/speedyrulz/ComfyUI/commit/bd2361444) | [#5](https://github.com/speedyrulz/ComfyUI/pull/5) |
| Qwen-Image 2.1 | Reference images encoded once for both prompts | [eb90281](https://github.com/speedyrulz/ComfyUI/commit/eb9028172) | [#3](https://github.com/speedyrulz/ComfyUI/pull/3) |
| Memory | Pinned-memory budget under WSL2, multi-GPU pin locking | [7b881dc](https://github.com/speedyrulz/ComfyUI/commit/7b881dcba) | [#1](https://github.com/speedyrulz/ComfyUI/pull/1) |
| Memory | Offload stream registry guarded while it is synchronized | [2757636](https://github.com/speedyrulz/ComfyUI/commit/275763681) | direct |
| Loading | Text encoders in the transformers `Qwen3_5TextModel` layout | [56e973a](https://github.com/speedyrulz/ComfyUI/commit/56e973a4e) | [#1](https://github.com/speedyrulz/ComfyUI/pull/1) |
| Loading | Wan 2.2 VAEs in the diffusers `AutoencoderKLWan` layout | [56e973a](https://github.com/speedyrulz/ComfyUI/commit/56e973a4e), [743a13a](https://github.com/speedyrulz/ComfyUI/commit/743a13ac9) | [#1](https://github.com/speedyrulz/ComfyUI/pull/1), [#5](https://github.com/speedyrulz/ComfyUI/pull/5) |
| Fix | OFT and BOFT adapters on bf16 and fp16 weights | [b60adb0](https://github.com/speedyrulz/ComfyUI/commit/b60adb0b9) | direct |
| Fix | Saving models with integer-quantized weights | [af0e7f3](https://github.com/speedyrulz/ComfyUI/commit/af0e7f362) | direct |
| Fix | Llama causal mask for a multi-token pass after a cached prefix | [eb90281](https://github.com/speedyrulz/ComfyUI/commit/eb9028172) | [#3](https://github.com/speedyrulz/ComfyUI/pull/3) |

## PAN 2

PAN 2 is a video diffusion transformer from IFM. The fork adds it as a native ComfyUI model, so it loads with the regular loaders and samples with the regular samplers. The full guide is on [PAN 2](PAN-2), and the speed options are on [PAN 2 Speed and Memory](PAN-2-Speed-and-Memory).

**Model support** ([56e973a](https://github.com/speedyrulz/ComfyUI/commit/56e973a4e))
- `comfy/ldm/pan2/model.py` ports diffusers' `PAN2Transformer3DModel` and keeps its parameter names, so the diffusers weights and quantized copies of them load unchanged. It was checked against the diffusers reference: identical transformer output on a small random model, matching VAE encode and decode, and identical prompt token ids.
- The model is detected automatically from its weights (`transformer_blocks.0.scale_shift_table_context` together with `context_refiner.*`).
- Text encoder: stock Qwen3.5-9B with PAN 2's system prompt, conditioning on `hidden_states[-3]` for the tokens after the user header. It loads with Load CLIP and the new CLIP type `pan2`.
- Nodes: **PAN 2 Text/Image To Video** (empty latent, first-frame conditioning, first latent frame left unguided as in the reference sampler) and **PAN 2 Default Negative Prompt** (the negative prompt PAN 2 was released with).

**PAN 2 Text Encode** ([ff7e91c](https://github.com/speedyrulz/ComfyUI/commit/ff7e91c4a))
PAN 2 prompts are JSON captions. The regular CLIP Text Encode box applies dynamic prompt syntax in the frontend, which removes `{` and `}` and picks one side of every `|` (as in `<|Subject1|>`). This node takes the text unchanged.

**Token-sliced float32 steps** ([62a8885](https://github.com/speedyrulz/ComfyUI/commit/62a8885b1), [aec3aaa](https://github.com/speedyrulz/ComfyUI/commit/aec3aaabd))
The reference runs the modulated norms and the gated residuals in float32 over the whole video sequence. Each of them works on one token at a time, so the fork runs them 8192 tokens at a time instead of keeping several float32 copies of the sequence. The feed-forward network, whose video branch is 8× the model width, runs the same way. Output is bit-identical to the unsliced path.

**PAN 2 Spectrum** ([469e64b](https://github.com/speedyrulz/ComfyUI/commit/469e64b43), [bdca17b](https://github.com/speedyrulz/ComfyUI/commit/bdca17b4f))
This node skips the transformer on some sampling steps and forecasts its output from the steps that did run, following Spectrum (Han et al., [arXiv 2603.01623](https://arxiv.org/abs/2603.01623)). At 640×352, 49 frames and 50 steps, 15 of the 50 steps ran the model, and sampling took 58 s instead of 149 s. Since bdca17b, each sampling run gets its own forecaster, so the kept states are freed when the run ends, including a cancelled one.

**PAN 2 Mem Eff Sage Attention** ([aec3aaa](https://github.com/speedyrulz/ComfyUI/commit/aec3aaabd))
This node runs the joint video and text attention with SageAttention and frees the full-size queries, keys and values as soon as they are quantized. At 1248×704 and 121 frames with the NVFP4 checkpoint on an RTX 5060 Ti, a step took 25.7 s instead of 42.6 s.

**Bf16 weights with dynamic VRAM off** ([3c66256](https://github.com/speedyrulz/ComfyUI/commit/3c6625611))
PAN 2 computes its timestep modulation in float32. With dynamic VRAM, every layer converts its weights to the input's dtype, so this worked. With dynamic VRAM off (`--highvram`, `--gpu-only`, `--disable-dynamic-vram`, CPU, or GPUs without dynamic VRAM support), a bf16 checkpoint got layers that don't convert, and sampling failed with `mat1 and mat2 must have the same dtype`. The modulation layers now always convert. Quantized checkpoints were never affected.

**Fused RMSNorm + RoPE** ([bd23614](https://github.com/speedyrulz/ComfyUI/commit/bd2361444))
The query/key RMSNorm and the rotary embedding now run as one in-place Comfy Kitchen kernel (`rms_rope_`), as MiniMax and Qwen-Image 2.1 already do. On an RTX 4060 Ti with Sage attention, one block at 34k tokens takes 862 ms instead of 939 ms, with the same peak memory. The output differs from before only at bf16 rounding level.

## Qwen-Image 2.1

**Reference images encoded once** ([eb90281](https://github.com/speedyrulz/ComfyUI/commit/eb9028172))
Text Encode Qwen Image 2.1 used to encode the positive and the negative prompt from scratch, so the Qwen3-VL vision tower and the language model's pass over every image token ran twice. With a 4 MP reference that is about 16k vision patches and 4k image tokens per pass. The two prompts share everything up to the last reference image, so the node now runs the vision tower once per image and keeps that prefix's KV cache. Each prompt then encodes only its own text. The result matches the plain encode to float rounding. See [Qwen-Image 2.1 Prompt Encoding](Qwen-Image-Prompt-Encoding).

The same commit fixes the causal mask in `Llama2_.forward` for a pass of several tokens on top of a cached prefix: the mask is now `new tokens × (cached + new tokens)` instead of square.

## Memory and multiple GPUs

**WSL2 pinned-memory budget** ([7b881dc](https://github.com/speedyrulz/ComfyUI/commit/7b881dcba))
Under WSL2 the GPU driver is the Windows host's, and it pins the memory under the Windows limit. ComfyUI used the Linux budget (up to 90% of RAM), which led to `CUDA error: out of memory` during host-to-device copies while the GPUs still had free VRAM. WSL2 now gets the Windows budget of 40% of RAM.

**Multi-GPU pin locking** ([7b881dc](https://github.com/speedyrulz/ComfyUI/commit/7b881dcba))
With MultiGPU CFG split, each GPU loads its weights from its own thread, but the pin bookkeeping is shared. One device could evict pins that the other still had copies queued from, which ended in `illegal memory access`. The weight cast, writeback and prefetch paths now share one lock, and queued copies are settled before pins are evicted when more than one device has offload streams.

**Offload stream registry** ([2757636](https://github.com/speedyrulz/ComfyUI/commit/275763681))
Synchronizing all offload streams iterated the stream registry while another device could register its streams from its own thread, which raised `RuntimeError: dictionary changed size during iteration`. Registration and the snapshot used for syncing now share a lock, and the streams are synchronized outside it.

Details on [Pinned Memory and Multi-GPU](Pinned-Memory-and-Multi-GPU).

## Loading

**Qwen3.5 text encoders in the transformers layout** ([56e973a](https://github.com/speedyrulz/ComfyUI/commit/56e973a4e))
Load CLIP accepts Qwen3.5 text encoders saved as a bare transformers `Qwen3_5TextModel` (keys such as `layers.0.linear_attn.A_log`, no `model.` prefix), for every Qwen3.5 size.

**Diffusers Wan 2.2 VAEs** ([56e973a](https://github.com/speedyrulz/ComfyUI/commit/56e973a4e), [743a13a](https://github.com/speedyrulz/ComfyUI/commit/743a13ac9))
Load VAE converts a Wan 2.2 VAE saved in diffusers' `AutoencoderKLWan` layout to ComfyUI's key names at load time. All 196 keys and shapes match. Since 743a13a, only the Wan 2.2 residual layout is converted; a diffusers Wan 2.1 VAE used to match too and failed with `KeyError: ('encoder', '0')`.

## Other fixes

**OFT and BOFT on bf16 and fp16 weights** ([b60adb0](https://github.com/speedyrulz/ComfyUI/commit/b60adb0b9))
The Cayley transform multiplied a bf16 or fp16 matrix by a float32 inverse, which failed with a dtype mismatch, so OFT and BOFT LoRAs could not be applied to bf16 or fp16 models. Both factors are now computed in float32 and the result is converted back.

**Saving integer-quantized models** ([af0e7f3](https://github.com/speedyrulz/ComfyUI/commit/af0e7f362))
Saving a model whose weights are quantized to integers (for example an int8 checkpoint with a LoRA, through Save Model or Save Checkpoint) wrapped the int8 pieces in parameters that required gradients, which PyTorch rejects for integer tensors. They are now created without gradients.
