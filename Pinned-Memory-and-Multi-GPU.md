# Pinned Memory and Multi-GPU

This page explains what the fork changes in ComfyUI's pinned-memory handling, why, and the related launch options. The changes are in [7b881dc](https://github.com/speedyrulz/ComfyUI/commit/7b881dcba) and [2757636](https://github.com/speedyrulz/ComfyUI/commit/275763681).

## Background: pinned memory in ComfyUI

With dynamic VRAM (the default on NVIDIA GPUs), ComfyUI keeps model weights in system RAM and streams them to the GPU as each layer runs. Copies from **pinned** (page-locked) RAM are faster and can run asynchronously, overlapping with compute. So ComfyUI pins as much of the weights as its pinned-memory budget allows, and evicts pins when it needs RAM for something else.

Pinned memory can't be swapped out, so the operating system limits how much a process may pin. ComfyUI's budget:

| Platform | Budget |
|---|---|
| Windows | 40% of RAM (the Windows limit is about 50%) |
| Linux | up to 90% of RAM, adjusted for swap and container limits |
| WSL2 (this fork) | 40% of RAM, like Windows |

## WSL2 gets the Windows budget

Under WSL2 the GPU belongs to the Windows host, and the Windows driver does the pinning, with the Windows limit. Upstream ComfyUI sees Linux and uses the Linux budget, so it can try to pin far more than the driver allows. The symptom was `CUDA error: out of memory` from a host-to-device copy while the GPUs still had free VRAM, typically with large models or two model copies (MultiGPU).

The fork detects WSL2 from the kernel release string (it contains `microsoft`) and uses the Windows budget there.

## Two GPUs loading weights at once

**MultiGPU CFG Split** runs the conditional and unconditional batches on different GPUs, each from its own thread. The pin bookkeeping (budgets, registrations, evictions) is shared by every device. Without coordination, one device's thread could evict a pin that the other device still had a copy queued from, which ended in `illegal memory access` once the two model copies no longer fit the pin budget.

The fork adds:

- **one lock (`PIN_LOCK`)** around the paths that queue copies out of pins: the weight cast for each layer, weight writeback and block prefetch. Pin eviction triggered from those paths runs under the same lock, so it can't happen while another device is between finding a pin and queuing its copy.
- **settling queued copies before eviction:** when more than one device has offload streams, all of them are synchronized before pins are unregistered or freed.
- **a lock on the offload stream registry** ([2757636](https://github.com/speedyrulz/ComfyUI/commit/275763681)): synchronizing all streams used to iterate the registry while another device could add its streams from its own thread, raising `RuntimeError: dictionary changed size during iteration`. Registration and the snapshot used for syncing now share a lock, and the streams are synchronized outside it, so registration never waits on a sync.

With one GPU the lock is never contended and costs nothing measurable.

## Related launch options

| Flag | Effect |
|---|---|
| `--disable-pinned-memory` | Don't pin at all. Slower weight streaming, but no pinned-memory limits to hit |
| `--high-ram` | Skips the RAM-pressure checks before pinning; can improve performance a little on machines with plenty of RAM |
| `--vram-headroom N` | Keep N GB of VRAM free on top of the default, for dynamic VRAM |
| `--async-offload N` | Async weight offloading with N streams per GPU (default 2; on by default on NVIDIA) |
| `--disable-dynamic-vram` | Use the older estimate-based loading instead of dynamic VRAM |
| `--cuda-device N` | Make only the listed GPUs visible to ComfyUI (for example `0` or `0,1`) |
| `--default-device N` | Use GPU N by default while keeping the others visible, for MultiGPU and device-selection nodes |

PyTorch and `nvidia-smi` can number the GPUs differently (PyTorch puts the fastest first unless `CUDA_DEVICE_ORDER=PCI_BUS_ID` is set). ComfyUI's flags use PyTorch's numbering, so check the device names in the startup log.

## WSL2 tips

- WSL2 limits its own RAM (by default half of the host's). The pinned-memory budget is a share of what WSL2 sees, so raising `memory=` in `.wslconfig` raises it too.
- Keep model files on the Linux filesystem (for example under your home directory), not under `/mnt/c`. Reading through the Windows mount is much slower, and dynamic VRAM reads weights on demand.
