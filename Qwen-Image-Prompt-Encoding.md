# Qwen-Image 2.1 Prompt Encoding

In this fork, **Text Encode Qwen Image 2.1** (`TextEncodeQwenImage21`) encodes the reference images once and shares them between the positive and the negative prompt. Upstream encodes both prompts from scratch. The conditioning it produces is the same; only the work done to get it changes. Added in [eb90281](https://github.com/speedyrulz/ComfyUI/commit/eb9028172) ([#3](https://github.com/speedyrulz/ComfyUI/pull/3)).

## What it saves

The node feeds every reference image to the Qwen3-VL text encoder twice, once for each prompt. Each time, two expensive things run:

1. the **vision tower** over the image's 16×16-pixel patches;
2. the **language model** over the image tokens (one per 32×32 pixels, after the 2×2 merge), on top of the system turn.

| Reference size | Vision patches | Image tokens |
|---|---|---|
| 1 MP (`resolution` 1024, the default) | about 4k | about 1k |
| 4 MP (`resolution` 2048) | about 16k | about 4k |

The positive and the negative prompt are identical up to the end of the last reference image: system turn, user header, images. Only the text after that differs. The language model is causal, so the hidden states and keys/values of that shared prefix are the same for both prompts.

The node now:

1. runs the vision tower once per image and caches the result for the second prompt;
2. runs the language model over the shared prefix once and keeps its KV cache;
3. encodes each prompt's own text on top of that cache, and joins the prefix's hidden states with the text's.

So the negative prompt costs only its own text. This matters even at CFG 1, where the negative isn't used for sampling but the node still encodes it.

The result matches the plain encode to float rounding. This is checked by `tests-unit/comfy_test/qwen_image21_prefix_share_test.py`, which compares the shared and plain encodes on a tiny random Qwen3-VL. It covers an empty and a non-empty negative, with and without `keep_vision`. It also checks that the vision tower runs once per image instead of once per prompt, and that new images don't reuse an old prefix.

## When sharing is skipped

The node falls back to two independent encodes when:

- **no reference images** are connected (there is no shared prefix worth caching);
- the CLIP has **scheduled hooks** (CLIP hooks with a schedule), whose weights change between the two encodes;
- the encode is not a single unpadded sequence with text after the last image (for example a batch of several sequences, or padding in the attention mask).

## Memory

The cached prefix lives only while the node runs. The KV cache covers the system turn and the image tokens across all layers of the 8B text model. That is a few hundred MB for two 1 MP images, and it is released before sampling starts.

## Implementation notes

For anyone merging upstream changes into these files:

- `comfy/text_encoders/qwen_image21.py`: `QwenImage21Qwen3VLClipModel.forward` holds the shared-prefix path, keyed by the token ids and the identity of each image in the prefix. `QwenImage21TEModel.encode_token_weights` passes the shared dict in.
- `comfy/text_encoders/qwen3vl.py`: `Qwen3VL.vision_cache`, an optional per-call cache of vision tower outputs keyed by image identity.
- `comfy_extras/nodes_qwen.py`: the node creates one `prefix_share` dict for both encodes and drops it before returning.
- `comfy/text_encoders/llama.py`: the causal mask for a pass of several tokens on top of a cached prefix is `new tokens × (cached + new tokens)`. It used to be square, which only worked without a cached prefix.
