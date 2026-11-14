# Running and Configuration

## Starting ComfyUI

From the ComfyUI folder, with your virtual environment active:

```bash
python main.py
```

Then open http://127.0.0.1:8188 in a browser. `python main.py --help` lists every option.

## Common command-line options

**Network and folders**

| Flag | Effect |
|---|---|
| `--listen [IP]` | Listen on another address. Without a value, it listens on all interfaces (`0.0.0.0` and `::`) |
| `--port N` | Port to listen on (default 8188) |
| `--auto-launch` | Open the browser when ComfyUI starts |
| `--base-directory DIR` | Base folder for models, custom nodes, input and output |
| `--input-directory DIR`, `--output-directory DIR` | Override the input or output folder |
| `--enable-cors-header [ORIGIN]` | Allow cross-origin requests from ORIGIN, or from anywhere without a value |

**GPU and memory**

| Flag | Effect |
|---|---|
| `--cuda-device IDS` | Make only these GPUs visible, for example `0` or `0,1` |
| `--default-device N` | Use GPU N by default; the other GPUs stay visible |
| `--vram-headroom GB` | Keep this much extra VRAM free under dynamic VRAM |
| `--disable-dynamic-vram` | Use estimate-based model loading instead of dynamic VRAM |
| `--highvram` | Keep models in VRAM after use (turns dynamic VRAM off) |
| `--gpu-only` | Store and run everything on the GPU (turns dynamic VRAM off) |
| `--lowvram` | For estimate-based loading only; does nothing under dynamic VRAM |
| `--novram` | For when `--lowvram` isn't enough (turns dynamic VRAM off) |
| `--cpu` | Run everything on the CPU (slow) |
| `--disable-pinned-memory`, `--high-ram`, `--async-offload N` | See [Pinned Memory and Multi-GPU](Pinned-Memory-and-Multi-GPU) |

**Attention**

| Flag | Effect |
|---|---|
| `--use-sage-attention` | Use SageAttention for attention (needs the `sageattention` package) |
| `--use-ck-attention` | Use Comfy Kitchen's int8 attention |

**Previews, privacy and the frontend**

| Flag | Effect |
|---|---|
| `--preview-method auto\|latent2rgb\|taesd` | Show previews while sampling ([details](#high-quality-previews)) |
| `--offline` | Stop the frontend from contacting the internet (via a restrictive Content-Security-Policy) and disable the partner API nodes |
| `--disable-partner-nodes` | Disable only the partner API nodes |
| `--front-end-version REPO@VERSION` | Use another frontend version ([details](#frontend-versions)) |
| `--tls-keyfile`, `--tls-certfile` | Serve over HTTPS ([details](#tlsssl)) |

ComfyUI's core doesn't download anything unless you ask it to. `--offline` also keeps the frontend and the optional paid [partner nodes](https://docs.comfy.org/tutorials/partner-nodes/overview) from going online.

## AMD GPUs

For cards that ROCm doesn't officially support, try overriding the GFX version:

| Cards | Command |
|---|---|
| RX 6700, 6600 and other RDNA 2 or older | `HSA_OVERRIDE_GFX_VERSION=10.3.0 python main.py` |
| RX 7600 and other RDNA 3 | `HSA_OVERRIDE_GFX_VERSION=11.0.0 python main.py` |

Setting `PYTORCH_TUNABLEOP_ENABLED=1` might speed things up, at the cost of a very slow first run.

## ComfyUI-Manager

Setup is on [Installation](Installation#comfyui-manager).

| Flag | Effect |
|---|---|
| `--enable-manager` | Enable ComfyUI-Manager |
| `--enable-manager-legacy-ui` | Use the legacy manager UI instead of the new one (implies `--enable-manager`) |
| `--disable-manager-ui` | Disable the manager UI and endpoints while keeping background features such as security checks and scheduled installation completion (requires `--enable-manager`) |

## Model paths

ComfyUI looks for models in the subfolders of `models/` (see [Installation](Installation#model-folders)). To add more locations, for example another UI's model folders or a second drive:

1. Copy `extra_model_paths.yaml.example` to `extra_model_paths.yaml` in the ComfyUI folder.
2. Edit the paths; the example file explains each entry.
3. Restart ComfyUI.

## High-quality previews

Use `--preview-method auto` to enable previews during sampling. The default fast preview is low resolution. For better previews with [TAESD](https://github.com/madebyollin/taesd):

1. Download `taesd_decoder.pth`, `taesdxl_decoder.pth`, `taesd3_decoder.pth` and `taef1_decoder.pth` from the [TAESD repository](https://github.com/madebyollin/taesd/).
2. Put them in `models/vae_approx`.
3. Restart ComfyUI with `--preview-method taesd`.

## TLS/SSL

To serve ComfyUI over HTTPS, create a key and certificate. A self-signed one is fine for personal use but not for shared or production use:

```bash
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -sha256 -days 3650 -nodes -subj "/C=XX/ST=StateName/L=CityName/O=CompanyName/OU=CompanySectionName/CN=CommonNameOrHostname"
```

Then start ComfyUI with `--tls-keyfile key.pem --tls-certfile cert.pem`. It is now at `https://...` instead of `http://...`.

On Windows, you can run the command with [alexisrolland/docker-openssl](https://github.com/alexisrolland/docker-openssl) or one of the [third-party OpenSSL builds](https://wiki.openssl.org/index.php/Binaries). With a container, the `-v` volume mount can be a relative path: `-v ".\:/openssl-certs"` writes the files to the current folder.

## Frontend versions

The frontend lives in its own repository, [ComfyUI Frontend](https://github.com/Comfy-Org/ComfyUI_frontend), and is installed as the `comfyui-frontend-package` pip package. The version pinned in `requirements.txt` is updated about every two weeks; the frontend repository has daily releases.

- Latest daily release: `--front-end-version Comfy-Org/ComfyUI_frontend@latest`
- A specific version: `--front-end-version Comfy-Org/ComfyUI_frontend@1.2.2`

Report frontend bugs and feature requests in the [frontend repository](https://github.com/Comfy-Org/ComfyUI_frontend).
