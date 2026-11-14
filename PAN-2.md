# PAN 2

PAN 2 is a text-to-video and image-to-video diffusion transformer from IFM, released for diffusers as [`IFM/PAN2`](https://huggingface.co/IFM/PAN2). This fork runs it as a native ComfyUI model: the standard loaders load it, the standard samplers sample it, and four small nodes cover what is specific to PAN 2. Upstream ComfyUI does not support it.

For speed options (Spectrum step forecasting, Mem Eff Sage Attention) see [PAN 2 Speed and Memory](PAN-2-Speed-and-Memory).

## The model at a glance

| | |
|---|---|
| Transformer | 44 joint blocks over a video stream and a text stream, plus 4 text refiner blocks; 4096 wide, 32 heads of 128; about 29B parameters |
| Text encoder | Qwen3.5-9B, unmodified; PAN 2 conditions on `hidden_states[-3]` |
| VAE | Wan 2.2 VAE: 48 latent channels, 16× spatial and 4× temporal compression |
| Patch size | 1×2×2, so each latent frame of a 1248×704 video becomes 39 × 22 = 858 tokens |
| Input channels | 97: 48 for the noisy latent, 48 for first-frame conditioning, 1 mask channel |
| Frame rate | 24 fps; up to 481 frames (about 20 s) |
| Sampling | Rectified flow with shift 9.0 by default |
| Inference dtype | bf16 (fp32 on GPUs without bf16); quantized checkpoints compute through ComfyUI's quantized ops |

## Files and where they go

| Component | Folder | Load with | Notes |
|---|---|---|---|
| Diffusion model | `models/diffusion_models` | **Load Diffusion Model** | The transformer keeps diffusers' parameter names, so the diffusers weights load unchanged once they are in one `.safetensors` file. ComfyUI-quantized copies (int8, NVFP4) load the same way. |
| Text encoder | `models/text_encoders` | **Load CLIP**, type `pan2` | Stock Qwen3.5-9B. Accepted layouts: the full Qwen3.5 checkpoint (`model.language_model.*`), the bare transformers `Qwen3_5TextModel` (`layers.*`) and ComfyUI's own. MTP weights are optional. |
| VAE | `models/vae` | **Load VAE** | The Wan 2.2 VAE. A file in diffusers' `AutoencoderKLWan` layout is converted at load time. |

Approximate sizes: the transformer is about 58 GB in bf16, 28 GB in int8 and 16 GB in NVFP4. The text encoder is about 18 GB in bf16, 9 GB in int8 and 5 GB in NVFP4. The VAE is under 2 GB in fp16. With dynamic VRAM (the default on NVIDIA), ComfyUI streams weights from system RAM, so a model larger than your VRAM still runs, but it needs enough RAM (or a fast disk) to hold it.

The model config also declares the usual bundled-checkpoint prefixes (transformer under `model.diffusion_model.`, text encoder under `text_encoders.qwen35_9b.transformer.`, VAE under `vae.`), so a single file packaged that way can be loaded with **Load Checkpoint**.

## Nodes

All PAN 2 nodes are under **model/conditioning/pan2** and are marked experimental.

### PAN 2 Text Encode (`TextEncodePAN2`)

Encodes a prompt exactly as written. Use it instead of **CLIP Text Encode (Prompt)** for PAN 2. The regular box applies the frontend's dynamic prompt syntax, which removes `{` and `}` and picks one side of every `|`, so a JSON caption or a token such as `<|Subject1|>` would be changed before it reaches the model.

| Input | Type | Description |
|---|---|---|
| `clip` | CLIP | The PAN 2 text encoder (Load CLIP, type `pan2`) |
| `prompt` | multiline string | The structured world-state caption (JSON), or plain text |

The encoder wraps the prompt in PAN 2's chat template (system prompt *"You are a helpful assistant. Generate the video with the following instructions."*, an open think block after the assistant header) and keeps the hidden states of the tokens after the user header, up to 1536 tokens. Leading and trailing whitespace is trimmed, as the reference chat template does. A prompt that starts with `<|im_start|>` is used as its own template.

### PAN 2 Default Negative Prompt (`PAN2NegativePrompt`)

Outputs the structured negative prompt PAN 2 was released with, as a string. Every `time_range_sec` in it is set to span the whole clip. Connect its output to the `prompt` of a second **PAN 2 Text Encode**.

| Input | Default | Description |
|---|---|---|
| `length` | 241 | Number of video frames, the same as in PAN 2 Text/Image To Video |
| `fps` | 24.0 | Frame rate used to turn frames into seconds |

### PAN 2 Text/Image To Video (`PAN2ImageToVideo`)

Creates the empty video latent. With a start image it also adds first-frame conditioning.

| Input | Default | Description |
|---|---|---|
| `model` | | The PAN 2 model |
| `positive`, `negative` | | Conditioning from PAN 2 Text Encode |
| `vae` | | The Wan 2.2 VAE, used to encode the start image |
| `width`, `height` | 1248, 704 | Multiples of 32 |
| `length` | 241 | Frames at 24 fps, in steps of 4 (1, 5, 9, …); 241 is about 10 s, the model goes up to 481 |
| `batch_size` | 1 | Number of videos |
| `start_image` | optional | First frame for image-to-video; leave empty for text-to-video |

Outputs: `model`, `positive`, `negative`, `latent`.

With a start image, the node:
1. scales the first image to cover the canvas and center-crops it, as PAN 2 was trained;
2. encodes it with the VAE and puts it in the conditioning channels, with a mask that marks the first latent frame as given;
3. makes the first latent frame follow the positive prediction without guidance, as the reference sampler does. This is attached to the **model** output, so use that output for the sampler.

Without a start image, the model, positive and negative pass through unchanged and the conditioning channels stay zero.

## Workflows

### Text-to-video

```
Load Diffusion Model ───────────────────────────────┐
Load CLIP (type pan2) ─┬─ PAN 2 Text Encode ────────┤ positive
                       └─ PAN 2 Text Encode ────────┤ negative
PAN 2 Default Negative Prompt ─┘ (prompt)            │
Load VAE ────────────────────────────────────────────┤
                                                     ▼
                                   PAN 2 Text/Image To Video
                                     │ model │ positive │ negative │ latent
                                     ▼
                                 KSampler ── VAE Decode ── Create Video (24 fps) ── Save Video
```

1. **Load Diffusion Model** with the PAN 2 transformer. Optionally add **PAN 2 Spectrum** and **PAN 2 Mem Eff Sage Attention** after it ([PAN 2 Speed and Memory](PAN-2-Speed-and-Memory)).
2. **Load CLIP** with the Qwen3.5-9B text encoder, type `pan2`.
3. Two **PAN 2 Text Encode** nodes: one for your prompt, one fed by **PAN 2 Default Negative Prompt** (set its `length` to the same value as the video).
4. **Load VAE** with the Wan 2.2 VAE.
5. **PAN 2 Text/Image To Video** with your size and length.
6. **KSampler** (or SamplerCustom) with the model, positive, negative and latent from step 5.
7. **VAE Decode**, then **Create Video** at 24 fps and **Save Video**.

### Image-to-video

The same graph, with a **Load Image** connected to `start_image` of PAN 2 Text/Image To Video. Only the first image of the batch is used.

## Prompts

PAN 2 was trained on structured JSON captions that describe the world state of the clip. The released negative prompt shows the structure:

| Key | Content |
|---|---|
| `video_style` | Overall look and quality |
| `lighting` | Light, exposure and color |
| `perspective_view` | Camera geometry and viewpoint |
| `subjects_lifecycle` | One entry per subject: `subject_id` (such as `<\|Subject1\|>`), `display_name`, `subject_attribute` |
| `init_frame_visual_description` | What the first frame looks like |
| `events` | Timed events: `event_index`, `time_range_sec` (such as `"0 to 10"`), `event_description`, `camera_motion`, `contained_actions` |
| `quality` | Video quality, text and logo overlays, artifact tags |

Positive prompts use the same kind of caption. Plain text works too, but the structured form is what the model knows best. Always encode PAN 2 prompts with **PAN 2 Text Encode** (see above).

## Sampling notes

- **Shift.** The model's default flow shift is 9.0. To change it, put **ModelSamplingSD3** after the model loader.
- **CFG cost.** PAN 2 does not pad prompts, so a positive and a negative prompt of different lengths run as two separate passes per step, as in the reference. CFG above 1 roughly doubles the time per step; at CFG 1 ComfyUI skips the negative.
- **Token count.** Tokens per video = latent frames × (height / 32) × (width / 32), with latent frames = (length − 1) / 4 + 1. At 1248×704: 121 frames is 26,598 tokens, 241 frames is 52,338 tokens, 481 frames is 103,818 tokens. Attention cost grows with the square of this, so long clips slow down quickly.
- **Sizes that aren't multiples of 32.** The model pads its input to the patch size and crops the output, so other sizes run, but PAN 2 Text/Image To Video only offers multiples of 32.
- **Memory.** The float32 norms, residuals and the 8×-wide feed-forward run over 8192-token slices, so activation memory stays low on long videos without changing the output.

## Troubleshooting

| Problem | Cause and fix |
|---|---|
| Braces or `\|` disappear from the prompt, or `<\|Subject1\|>` turns into `Subject1` | The prompt went through CLIP Text Encode (Prompt), which applies dynamic prompts. Use **PAN 2 Text Encode**. |
| `mat1 and mat2 must have the same dtype` with a bf16 checkpoint | Fixed in [3c66256](https://github.com/speedyrulz/ComfyUI/commit/3c6625611). Update the fork. |
| The model loads as something else, or not at all | Detection needs `transformer_blocks.0.scale_shift_table_context` and `context_refiner.*` in the file. Check the transformer was saved with diffusers' parameter names, in one file. |
| Load CLIP fails for the text encoder | Choose type `pan2`. The file must be Qwen3.5-9B (hidden size 4096). |
| In image-to-video at CFG above 1, the first frame drifts from the start image | The step that leaves the first latent frame unguided is attached to the **model** output of PAN 2 Text/Image To Video. Use that output for the sampler, not the loader's model. |
| Very slow or out of memory on long clips | Lower `length` or the resolution, or use the options on [PAN 2 Speed and Memory](PAN-2-Speed-and-Memory). |
