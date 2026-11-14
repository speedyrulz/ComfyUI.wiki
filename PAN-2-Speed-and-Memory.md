# PAN 2 Speed and Memory

PAN 2 is a large model (about 29B parameters) and its attention cost grows with the square of the number of video tokens, so speed matters. This page covers the two optional nodes and the optimizations that are always on. For the model itself see [PAN 2](PAN-2).

| Option | Kind | What it does | Changes the output? |
|---|---|---|---|
| [PAN 2 Spectrum](#pan-2-spectrum-step-forecast) | Node | Skips the transformer on some steps and forecasts its result | Yes, somewhat |
| [PAN 2 Mem Eff Sage Attention](#pan-2-mem-eff-sage-attention) | Node | 8-bit joint attention that frees q, k and v early | Slightly |
| [Token-sliced float32 steps](#always-on-optimizations) | Built in | Norms, residuals and feed-forward over 8192-token slices | No (bit-identical) |
| [Fused RMSNorm + RoPE](#always-on-optimizations) | Built in | One Comfy Kitchen kernel for the q/k norm and rotary embedding | Only at bf16 rounding level |

Put the nodes between **Load Diffusion Model** and **PAN 2 Text/Image To Video**. They can be combined.

## PAN 2 Spectrum (Step Forecast)

`PAN2Spectrum` implements Spectrum (Han, Shi, Li, Ye, Guo, Ermon, *Adaptive Spectral Feature Forecasting for Diffusion Sampling Acceleration*, [arXiv 2603.01623](https://arxiv.org/abs/2603.01623), [official code](https://github.com/hanjq17/Spectrum), MIT).

### How it works

The hidden state after the last transformer block changes smoothly from one sampling step to the next. On an *actual* step the model runs as usual and that hidden state is kept. On a *forecast* step all 44 blocks are skipped: the hidden state is predicted from the kept ones, and only the output layer runs. The forecast blends two predictors:

- a ridge-regularized fit of Chebyshev polynomials over the step index (the *spectral* part, weighted by `blend`);
- a first-order step from the last two kept states (weighted by `1 − blend`).

Both are linear in the kept states, so the forecast is a weighted sum of them. The weights come from a tiny solve on the CPU, and the states are never copied into a coefficient matrix.

### Inputs

| Input | Default | Range | Description |
|---|---|---|---|
| `warmup_steps` | 5 | 2–1000 | Steps at the start that always run the model |
| `window_size` | 2.0 | 1–64 | After the warm-up, the model runs once every this many steps (rounded down). `1` with `flex_window` `0` turns forecasting off |
| `flex_window` | 0.75 | 0–16 | The window grows by this much after every actual step, so actual steps get sparser as sampling settles. `0` keeps a fixed spacing; higher is faster and less exact |
| `blend` | 0.5 | 0–1 | Share of the Chebyshev forecast; the rest is the straight step from the last two results |
| `degree` | 4 | 1–8 | Degree of the Chebyshev polynomials (advanced) |
| `ridge` | 0.1 | 0–100 | Regularization of the fit (advanced) |
| `final_steps` | 1 | 0–1000 | Steps at the end that always run the model (advanced) |
| `history` | system RAM | system RAM / GPU | Where the kept states live (advanced). GPU avoids copies but needs the VRAM |

### Which steps run the model

| Steps | Settings | Steps that run the model |
|---|---|---|
| 50 | defaults | 15: 0, 1, 2, 3, 4, 6, 8, 11, 15, 20, 25, 31, 38, 46, 49 |
| 50 | `flex_window` 0 | 28: 0–4, then every other step, and 49 |
| 50 | `window_size` 3 | 14: 0–4, 7, 10, 14, 19, 25, 31, 38, 46, 49 |
| 30 | defaults | 12: 0, 1, 2, 3, 4, 6, 8, 11, 15, 20, 25, 29 |

When a run finishes, the log shows how it went, for example `PAN 2 Spectrum: 50 steps, 15 ran the model, 35 forecast`.

### Measured

640×352, 49 frames, 50 steps, NVFP4 checkpoint, RTX 5060 Ti: 15 of the 50 steps ran the model, and sampling took **58 s instead of 149 s**. The video differs somewhat from a normal run, so compare a few seeds at your settings before relying on it.

### Memory

Each kept state is `tokens × 4096 × 2 bytes`, and up to 10 are kept per prompt. With CFG above 1 the positive and the negative prompt each keep their own.

| Video (1248×704) | Tokens | One state | Per prompt (10 states) |
|---|---|---|---|
| 121 frames | 26,598 | 218 MB | 2.2 GB |
| 241 frames | 52,338 | 429 MB | 4.3 GB |
| 481 frames | 103,818 | 850 MB | 8.5 GB |

With `history` set to system RAM, every actual step copies one state to RAM, and every forecast step reads the kept states back. That costs from a fraction of a second up to about two seconds per step at the largest size, which is small next to a full model step at that size. Each sampling run gets its own forecaster, and its states are freed when the run ends or is cancelled.

### Sampler compatibility

Spectrum finds the current step by matching the model call's sigma against the sampler's schedule.

- It is made for samplers that call the model once per step: euler and similar.
- Calls whose sigma is not on the schedule always run the model. These are the in-between evaluations of samplers that call the model more than once per step, such as heun, dpmpp_2s_ancestral or dpmpp_sde, so those samplers forecast less and gain less.
- A second call at the same step (for example a sampler that evaluates a step twice) runs the model and is not stored again.
- Prompts are tracked separately: positive and negative, and each conditioning, keep their own history.

## PAN 2 Mem Eff Sage Attention

`PAN2SageAttention` runs PAN 2's joint video and text attention with [SageAttention](https://github.com/thu-ml/SageAttention): int8 queries and keys, fp8 values. The node gets the only references to the full-size q, k and v, so they are freed as soon as they are quantized, which lowers peak VRAM during attention.

| Input | Default | Description |
|---|---|---|
| `head_chunks` | 1 | Attend this many groups of heads one after the other (1–32). More groups need less VRAM during attention and are a little slower |

- **Requirements:** the `sageattention` Python package. Without it, the node fails with "PAN 2 Mem Eff Sage Attention needs the sageattention package." SageAttention 2 builds are much faster than the 1.x release on PyPI.
- **KJNodes:** if [ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes) is loaded and every visible GPU has the same architecture, the node uses KJNodes' low-memory Sage routine. Otherwise it calls the `sageattention` package. The log says which one is used.
- **Scope:** only the joint attention of the 44 transformer blocks. The text refiner's attention uses ComfyUI's normal attention.
- **`--use-sage-attention`:** that launch flag already makes ComfyUI's attention use Sage everywhere. This node adds early freeing of q, k and v and the head groups on top.

**Measured:** 1248×704, 121 frames, NVFP4 checkpoint, RTX 5060 Ti: **25.7 s per step instead of 42.6 s**.

## Always-on optimizations

These need no node and no setting.

**Token-sliced float32 steps.** The reference runs the modulated norms and the gated residuals in float32 over the whole video sequence. Each of them works on one token at a time, so the fork runs them 8192 tokens at a time instead of keeping several float32 copies of the sequence. The feed-forward network runs the same way; its video branch is 8× the model width, so its intermediate used to be the largest activation in a block. The output is bit-identical to the unsliced path. Training uses the unsliced path.

- Feed-forward slices with the int8 checkpoint: 47.7 → 43.8 s per step, frames bit-identical.
- With the NVFP4 checkpoint the speed is the same, and frames differ at rounding level, because NVFP4 layers scale their input by its maximum over the whole tensor.

**Fused RMSNorm + RoPE.** The per-head RMSNorm and the rotary embedding of the queries and keys run as one in-place Comfy Kitchen kernel (`rms_rope_`), the same op MiniMax and Qwen-Image 2.1 use. It does one rounding to bf16 instead of two.

- One block at 34k tokens on an RTX 4060 Ti with Sage: **862 ms instead of 939 ms** (−8%), same peak memory.
- On a small random model the whole output differs from the previous code by 9e-4 (relative), which is bf16 rounding noise.

## Measurement conditions

All numbers above come from the commits that introduced each change. They were taken on an RTX 5060 Ti 16 GB or an RTX 4060 Ti 16 GB under WSL2, with ComfyUI's dynamic VRAM streaming the weights from system RAM. Absolute times depend on the GPU, the PCIe link and the checkpoint precision; the relative gains carry over better.
