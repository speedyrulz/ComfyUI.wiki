# Using ComfyUI

How ComfyUI runs a graph, and the prompt syntax it understands. For keyboard shortcuts see [Keyboard Shortcuts](Keyboard-Shortcuts); for ready-made workflows see upstream's [workflow templates](https://comfy.org/workflows) and older [examples](https://comfyanonymous.github.io/ComfyUI_examples/).

## How a graph runs

- **Only what leads to an output runs.** A node runs only if it feeds an output node (Save Image, Preview Image, Save Video and so on) and all of its required inputs are connected.
- **Only what changed runs again.** ComfyUI caches every node's result. Queue the same graph twice and only the first run does any work. Change the last part of a graph, and only that part and what depends on it runs again.
- **Workflows travel with the media.** Drag a generated PNG (or other supported media) onto the page, or open it, to load the full workflow that made it, including seeds.
- **Workflows are JSON.** Save and load them as `.json` files, or export them from the menu.

## Prompt weighting

Wrap a word or phrase in parentheses to change its emphasis:

- `(good code:1.2)` increases the weight to 1.2, and `(bad code:0.8)` decreases it to 0.8.
- `(word)` without a number uses 1.1.
- To type literal parentheses, escape them: `\(` and `\)`.

Many of the newer LLM-based text encoders (Qwen, Gemma, Flux.2, LTX and others) ignore this syntax and read the parentheses as written.

## Dynamic prompts

The frontend replaces `{a|b|c}` with one of the options, picked at random each time you queue. `{day|night}` becomes either `day` or `night`. Escape literal braces as `\{` and `\}`. Dynamic prompts also strip C-style comments: `// comment` and `/* comment */`.

This happens in the browser, before the prompt reaches ComfyUI. For prompts that must keep their braces and `|` characters, such as PAN 2's JSON captions, use a node that turns dynamic prompts off. [PAN 2 Text Encode](PAN-2#pan-2-text-encode-textencodepan2) does.

## Embeddings

Put textual inversion embeddings in `models/embeddings` and use them in a CLIP Text Encode prompt like this (the `.pt` extension can be left out):

```
embedding:embedding_filename.pt
```

## What ComfyUI supports

Upstream ComfyUI supports a wide range of models natively. Browse the [workflow library](https://comfy.org/workflows/) for maintained, ready-to-run templates. Some highlights:

- **Image generation:** Stable Diffusion 1.5, SDXL, SD3.5, Flux.1, Flux.2, Qwen Image, Z-Image, Hunyuan Image 2.1, HiDream, Lumina Image 2.0, Chroma, Anima, LongCat Image, Ideogram 4, Krea 2, MageFlow, Microsoft Lens, PixelDiT, Kandinsky 5, Ernie Image, Moss Image
- **Image editing:** Flux Kontext, Flux.2 Klein, Qwen Image Edit, HiDream E1.1 and O1, OmniGen2, Boogu, JoyImage Edit, MageFlow Edit, LongCat Image Edit, Fibo 2.0, Flux 3 image klein
- **Video generation:** Wan 2.1 and 2.2, LTX-Video 2 and 2.3, HunyuanVideo 1.5, Kandinsky 5 Video, CogVideoX, Cosmos Predict2, Bernini-R, SCAIL 2, Mochi, and in this fork [PAN 2](PAN-2)
- **Audio and video generation:** MiniMax H3, LTX-AV
- **Audio generation:** ACE-Step 1.5, Stable Audio 3, MiniMax Music 3, Yue 2
- **3D and vision:** Hunyuan3D 2.1, TripoSplat, SeedVR2, SUPIR, Depth Anything 3, MoGe, SAM 3 and 3.1, RT-DETRv4, BiRefNet
- **Text generation:** Gemma 3 and 4, Qwen3, Qwen3.5 and Qwen3-VL, including multimodal inputs

Other built-in features:

- complete checkpoints or separate diffusion models, VAEs, text encoders, LoRAs, ControlNets, adapters and upscalers;
- inpainting, outpainting, reference conditioning, masks and compositing, model merging, upscaling, frame interpolation, segmentation, depth estimation and media processing;
- reusable subgraphs, workflow templates, App Mode, and a local API for driving workflows from other programs;
- quantized models (fp8, int8, NVFP4 and more), with smart VRAM and RAM management and weight streaming;
- high bit depth images and video: 16-bit PNG, 32-bit EXR, 10-bit AVIF, and HDR formats;
- custom nodes, installed by hand into `custom_nodes/` or with [ComfyUI-Manager](Installation#comfyui-manager).
