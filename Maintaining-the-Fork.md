# Maintaining the Fork

How this fork stays in step with upstream, how changes get in, and what to watch for when merging.

## Remotes

| Remote | Repository | Role |
|---|---|---|
| `origin` | [speedyrulz/ComfyUI](https://github.com/speedyrulz/ComfyUI) | This fork; `master` is what users run |
| `upstream` | [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI) | The original project |

```bash
git remote add upstream https://github.com/Comfy-Org/ComfyUI.git
```

## Syncing with upstream

Upstream `master` moves several times a day. Merge it with a merge commit, not a rebase, so the fork's history and PR links stay intact. Like every other change, the sync goes through a PR:

```bash
git fetch upstream
git switch -c sync-upstream origin/master
git merge upstream/master -m "Merge upstream Comfy-Org/ComfyUI master"
# resolve conflicts, run the checks below
git push -u origin sync-upstream
# open a PR from sync-upstream into master, merge it, then delete the branch
```

Besides the [checks](#checks), `python main.py --quick-test-for-ci --cpu --disable-all-custom-nodes` loads every built-in node and exits. It is a quick way to catch an upstream change that breaks a fork node at import time.

To see what upstream has that the fork doesn't, and the other way round:

```bash
git log --oneline master..upstream/master            # upstream commits not merged yet
git log --oneline --no-merges upstream/master..master # fork-only commits
```

### Resolving conflicts

- **`README.md` is fork-specific.** Keep the fork's version (`git checkout --ours README.md`). If upstream's change matters (new install steps, new flags), port it to the matching wiki page: [Installation](Installation), [Running and Configuration](Running-and-Configuration), [Using ComfyUI](Using-ComfyUI) or [Keyboard Shortcuts](Keyboard-Shortcuts).
- **Shared files the fork touches** (list below): keep both sides. The fork's changes are small and local, so usually both upstream's and the fork's hunks survive.
- **Lists that both sides extend**, such as the CLIP type list in `nodes.py`, the `CLIPType` enum in `comfy/sd.py`, the model list in `comfy/supported_models.py` and the imports in `comfy/model_base.py`: keep every entry. The fork's PAN 2 entries sit next to MOSS-Image's.
- If upstream fixes a bug that the fork also fixed (see [Fork Changes](Fork-Changes)), take upstream's version and drop the fork's. That keeps future merges smaller.

## What the fork changes

**Files only in the fork**

| File | Contents |
|---|---|
| `comfy/ldm/pan2/model.py` | PAN 2 transformer |
| `comfy/ldm/pan2/forecast.py` | Spectrum step forecasting |
| `comfy/text_encoders/pan2.py` | PAN 2 tokenizer and text encoder |
| `comfy_extras/nodes_pan2.py` | PAN 2 nodes |
| `tests-unit/comfy_test/qwen_image21_prefix_share_test.py` | Qwen-Image 2.1 shared-prefix test |

**Upstream files the fork modifies**

| File | Why |
|---|---|
| `comfy/model_base.py` | `PAN2` model class |
| `comfy/model_detection.py` | PAN 2 detection |
| `comfy/supported_models.py` | `PAN2` model config |
| `comfy/sd.py` | `pan2` CLIP type, bare Qwen3.5 text-model layout, diffusers Wan 2.2 VAE conversion |
| `comfy/ldm/wan/vae2_2.py` | `convert_wan_diffusers_vae` |
| `nodes.py` | `pan2` in Load CLIP's type list, `nodes_pan2.py` in the built-in extras |
| `comfy/model_management.py` | WSL2 pinned-memory budget, `PIN_LOCK`, offload stream registry lock |
| `comfy/ops.py`, `comfy/model_prefetch.py` | Pin lock around casts, writeback and prefetch |
| `comfy/model_patcher.py` | Integer-quantized save fix |
| `comfy/weight_adapter/oft.py`, `boft.py` | Float32 Cayley transform |
| `comfy/text_encoders/qwen3vl.py`, `qwen_image21.py`, `comfy_extras/nodes_qwen.py` | Qwen-Image 2.1 shared prefix |
| `comfy/text_encoders/llama.py` | Causal mask with a cached prefix |
| `README.md` | Fork README |

## Making a change

1. Branch from an up-to-date `master`.
2. Keep the change small and follow [`AGENTS.md`](https://github.com/speedyrulz/ComfyUI/blob/master/AGENTS.md), upstream's engineering rules (narrow fixes, no new dependencies, no internet requests from core, native loaders and ops).
3. One coherent change per commit, with short subjects in the history's style: `Fix …`, `Add …`, `Support …`, `Use …`, `Remove …`.
4. Run the checks below.
5. Push the branch and open a PR against `master`. Keep the description short: the problem, the change, the tests run.
6. Merge with a merge commit, then delete the branch on GitHub and locally.
7. Add the change to [Fork Changes](Fork-Changes), and to the feature's wiki page if it changes behavior.

GitHub Actions are not enabled on the fork, so PRs show no checks. Run them locally.

## Checks

Lint the files you changed with ruff (configured in `pyproject.toml`):

```bash
pip install ruff
ruff check comfy/ldm/pan2/ comfy_extras/nodes_pan2.py
```

Unit tests:

```bash
pip install -r tests-unit/requirements.txt
python -m pytest tests-unit/comfy_test/qwen_image21_prefix_share_test.py tests-unit/comfy_test/model_detection_test.py tests-unit/comfy_test/model_management_test.py
```

For model changes, also compare outputs against the previous code with the same weights and seed (a small random model is enough to catch layout and math mistakes), and measure speed and peak memory on a representative size.

## Proposing changes upstream

Fork changes that fix upstream bugs (the OFT/BOFT fix, the integer-quantized save fix, the Llama causal mask, the offload stream registry lock, the WSL2 pin budget) are good candidates for upstream PRs. Once upstream merges an equivalent fix, the fork's copy can go at the next sync.
