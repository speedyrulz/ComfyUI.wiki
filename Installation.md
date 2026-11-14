# Installation

- [Installing this fork](#installing-this-fork)
- [Upstream installers](#upstream-installers): desktop app, Windows portable, comfy-cli
- [Manual install](#manual-install): Python and PyTorch versions, then per-GPU instructions
  - [NVIDIA](#nvidia) · [AMD on Linux](#amd-gpus-linux) · [AMD on Windows](#amd-gpus-windows-rocm-100) · [Intel](#intel-gpus-windows-and-linux) · [Apple silicon](#apple-mac-silicon) · [Ascend, Cambricon, Iluvatar](#other-accelerators)
- [Dependencies](#dependencies)
- [Model folders](#model-folders)
- [ComfyUI-Manager](#comfyui-manager)
- [Optional extras for the fork's features](#optional-extras-for-the-forks-features)

## Installing this fork

The desktop app, the Windows portable builds and comfy-cli all install **upstream** ComfyUI. To run this fork, install it manually:

```bash
git clone https://github.com/speedyrulz/ComfyUI
cd ComfyUI
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
```

Then install PyTorch for your GPU ([below](#manual-install)), install the [dependencies](#dependencies), and start it:

```bash
python main.py
```

To update later:

```bash
git pull
pip install -r requirements.txt
```

To switch an existing upstream clone to this fork instead:

```bash
git remote add fork https://github.com/speedyrulz/ComfyUI
git fetch fork
git checkout -B master fork/master
```

## Upstream installers

These install upstream ComfyUI, not this fork.

### Desktop app (Windows and macOS)

The [desktop app](https://comfy.org/download) is the easiest way to start with upstream ComfyUI.

### Windows portable

A portable standalone build for Windows runs on NVIDIA GPUs or on the CPU only. It is meant for users who want a self-contained folder; most users should prefer the desktop app.

- [Portable for NVIDIA GPUs](https://github.com/comfyanonymous/ComfyUI/releases/latest/download/ComfyUI_windows_portable_nvidia.7z) (20 series and newer). It comes with Python 3.13 and PyTorch CUDA 13.0; update your NVIDIA driver if it doesn't start.
- [Portable for NVIDIA GPUs with PyTorch CUDA 12.6 and Python 3.12](https://github.com/comfyanonymous/ComfyUI/releases/latest/download/ComfyUI_windows_portable_nvidia_cu126.7z) (10 series and older only; don't use it on 20 series and newer).
- [Portable for AMD GPUs](https://github.com/comfyanonymous/ComfyUI/releases/latest/download/ComfyUI_windows_portable_amd.7z)
- [Portable for Intel GPUs](https://github.com/comfyanonymous/ComfyUI/releases/latest/download/ComfyUI_windows_portable_intel.7z)

Extract it with [7-Zip](https://7-zip.org) or Windows Explorer and run it. If extraction fails, right-click the file → Properties → Unblock. Put models in the subfolders of `ComfyUI\models\` as described in [Model folders](#model-folders).

### Comfy Cloud

[Comfy Cloud](https://www.comfy.org/cloud) is upstream's paid hosted version, for running ComfyUI without local hardware.

### comfy-cli

[comfy-cli](https://docs.comfy.org/comfy-cli/getting-started) installs and starts ComfyUI from the command line:

```bash
pip install comfy-cli
comfy install
```

## Manual install

Supported on Windows and Linux for every GPU type, and on macOS with Apple silicon.

**Python.** 3.13 is very well supported. 3.14 works, but some custom nodes may have issues; its free-threaded build works, but some dependencies re-enable the GIL. If a custom node's dependencies fail on 3.13, try 3.12.

**PyTorch.** 2.7 is the minimum, but a newer version is strongly recommended. On NVIDIA 20 series and newer, a CUDA 13.0 (cu130) or newer build is required. Some features and optimizations only work on newer versions. Use the latest major PyTorch with the latest CUDA, unless it is less than two weeks old. If your PyTorch is more than six months old, update it.

Clone the repository (see [Installing this fork](#installing-this-fork)), install PyTorch for your hardware as below, then the [dependencies](#dependencies).

### NVIDIA

Stable PyTorch:

```bash
pip install torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/cu130
```

Nightly, which might be faster:

```bash
pip install --pre torch torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/cu132
```

If you get `Torch not compiled with CUDA enabled`, uninstall torch with `pip uninstall torch` and install it again with the command above.

### AMD GPUs (Linux)

Stable PyTorch with ROCm:

```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/rocm7.2
```

Nightly with ROCm 7.2, which might be faster:

```bash
pip install --pre torch torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/rocm7.2
```

For cards that ROCm doesn't officially support, see [Running and Configuration](Running-and-Configuration#amd-gpus).

### AMD GPUs (Windows, ROCm 10.0)

Use AMD's [multi-architecture PyTorch packages](https://rocm.docs.amd.com/projects/ai-ecosystem/en/latest/frameworks/pytorch/install.html). The `device-*` extras install your GPU's kernels and the matching ROCm runtime; no separate HIP SDK is needed. You need Windows 11, a current [AMD graphics driver](https://www.amd.com/en/support/download/drivers.html) and 64-bit Python 3.13.

ROCm 10.0.0 with PyTorch 2.13:

```bat
pip install --index-url https://stable.repo.amd.com/rocm/whl-next/ "torch[device-all]==2.13.0+rocm10.0.0" "torchvision[device-all]==0.28.0+rocm10.0.0" "torchaudio==2.11.0.2+rocm10.0.0"
```

`device-all` installs kernels for every supported GPU. To download less, replace **both** occurrences of `device-all` with your GPU's target:

| GPU | Device extra |
|---|---|
| RX 9070 / XT, Radeon AI PRO R9700 | `device-gfx1201` |
| RX 9060 / XT | `device-gfx1200` |
| RX 7900 XT / XTX | `device-gfx1100` |
| RX 7700 XT / 7800 XT | `device-gfx1101` |
| RX 7600 / XT | `device-gfx1102` |
| Ryzen AI Max / Max+ (Strix Halo) | `device-gfx1151` |

The table only lists examples. RDNA 2, RDNA 3, RDNA 3.5 and RDNA 4 are supported; for other models see AMD's [GPU target table](https://github.com/ROCm/TheRock/blob/main/RELEASES.md#gfx-target-lookup-table) and [ROCm compatibility matrix](https://rocm.docs.amd.com/en/docs-10.0.0/compatibility/compatibility-matrix.html).

### Intel GPUs (Windows and Linux)

Intel Arc GPUs use native PyTorch with `torch.xpu` ([more information](https://pytorch.org/docs/main/notes/get_start_xpu.html)):

```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/xpu
```

Nightly, which might be faster:

```bash
pip install --pre torch torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/xpu
```

### Apple Mac silicon

ComfyUI runs on Apple silicon (M1 to M4) with any recent macOS.

1. Install the latest PyTorch nightly, following Apple's [Accelerated PyTorch training on Mac](https://developer.apple.com/metal/pytorch/) guide.
2. Clone the repository as above and install the [dependencies](#dependencies).
3. Start ComfyUI with `python main.py`.

### Other accelerators

**Huawei Ascend NPUs** (torch_npu). Check the prerequisites on the [installation page](https://ascend.github.io/docs/sources/ascend/quick_install.html), then:
1. Install the kernel version recommended by torch-npu, if needed.
2. Install the Ascend Basekit (driver, firmware and CANN) for your platform.
3. Install torch-npu following its [installation instructions](https://ascend.github.io/docs/sources/pytorch/install.html#pytorch).
4. Follow the manual install for Linux above and run ComfyUI.

**Cambricon MLUs** (torch_mlu).
1. Install the Cambricon CNToolkit following its [installation guide](https://www.cambricon.com/docs/sdk_1.15.0/cntoolkit_3.7.2/cntoolkit_install_3.7.2/index.html).
2. Install PyTorch (torch_mlu) following its [installation guide](https://www.cambricon.com/docs/sdk_1.15.0/cambricon_pytorch_1.17.0/user_guide_1.9/index.html).
3. Start ComfyUI with `python main.py`.

**Iluvatar Corex.**
1. Install the Iluvatar Corex Toolkit following its [installation guide](https://support.iluvatar.com/#/DocumentCentre?id=1&nameCenter=2&productId=520117912052801536).
2. Start ComfyUI with `python main.py`.

## Dependencies

From inside the ComfyUI folder, with your virtual environment active:

```bash
pip install -r requirements.txt
```

## Model folders

Models go in the subfolders of `models/`. The most common ones:

| Folder | Contents | Loader node |
|---|---|---|
| `models/checkpoints` | Complete checkpoints (model, text encoder and VAE in one file) | Load Checkpoint |
| `models/diffusion_models` | Diffusion models on their own | Load Diffusion Model |
| `models/text_encoders` | Text encoders | Load CLIP, Load CLIP (Dual) |
| `models/vae` | VAEs | Load VAE |
| `models/loras` | LoRAs and other adapters | Load LoRA, Load LoRA (Model and CLIP) |
| `models/controlnet` | ControlNets | Load ControlNet Model |
| `models/upscale_models` | Upscalers | Load Upscale Model |
| `models/embeddings` | Textual inversion embeddings | used in prompts, see [Using ComfyUI](Using-ComfyUI#embeddings) |
| `models/vae_approx` | TAESD preview decoders | used by `--preview-method taesd` |

Smaller models often come as one checkpoint; larger ones usually come as separate files. Follow each model's instructions for which folder each file goes in.

To share models with another UI, or keep them on another drive, copy [`extra_model_paths.yaml.example`](https://github.com/speedyrulz/ComfyUI/blob/master/extra_model_paths.yaml.example) to `extra_model_paths.yaml` and edit the paths. See [Running and Configuration](Running-and-Configuration#model-paths).

## ComfyUI-Manager

[ComfyUI-Manager](https://github.com/Comfy-Org/ComfyUI-Manager/tree/manager-v4) installs, updates and manages custom nodes.

1. Install its dependencies:
   ```bash
   pip install -r manager_requirements.txt
   ```
2. Start ComfyUI with `--enable-manager`:
   ```bash
   python main.py --enable-manager
   ```

Its other flags are in [Running and Configuration](Running-and-Configuration#comfyui-manager).

## Optional extras for the fork's features

| For | Install |
|---|---|
| **PAN 2 Mem Eff Sage Attention** node, or `--use-sage-attention` | The `sageattention` package. SageAttention 2 is much faster than the 1.x release on PyPI; build it from [the SageAttention repository](https://github.com/thu-ml/SageAttention) or use a wheel built for your PyTorch and CUDA versions. |
| The low-memory Sage routine used by that node | [ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes) in `custom_nodes/` (optional) |
| PAN 2 itself | Model files only; see [PAN 2](PAN-2#files-and-where-they-go) |
