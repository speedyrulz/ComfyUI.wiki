# Upstream Project

This fork is built on [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI). This page collects upstream's own process and support information. For anything that isn't one of the fork's additions, upstream's channels are the place to ask.

## Release process

Upstream targets a weekly release on Mondays, though model releases and large changes often shift it. Three repositories work together:

1. **[ComfyUI core](https://github.com/comfyanonymous/ComfyUI)**
   - A new stable version (for example v0.7.0) roughly every two weeks.
   - Since v0.4.0, patch versions carry fixes backported to the current stable release. Minor versions are releases from the `master` branch. Patch versions may still be used on `master` when a backport makes no sense.
   - Commits between stable tags can be very unstable and may break custom nodes.
   - Core is the base of the desktop release.
2. **[Comfy Desktop](https://github.com/Comfy-Org/Comfy-Desktop)**: builds a release from the latest stable core.
3. **[ComfyUI Frontend](https://github.com/Comfy-Org/ComfyUI_frontend)**: frontend updates are merged into core every two weeks or more; features freeze for the coming core release while development continues for the next.

This fork follows upstream `master`, not the stable tags. See [Maintaining the Fork](Maintaining-the-Fork).

## Frontend development

Since August 15, 2024 the frontend lives in its own repository, [ComfyUI Frontend](https://github.com/Comfy-Org/ComfyUI_frontend). Its compiled files are published to PyPI as [comfyui-frontend-package](https://pypi.org/project/comfyui-frontend-package) and installed as a ComfyUI dependency. Report frontend bugs and feature requests there. To run a newer frontend than the pinned one, see [Running and Configuration](Running-and-Configuration#frontend-versions).

## Documentation and examples

- [docs.comfy.org](https://docs.comfy.org): official documentation
- [comfy.org/workflows](https://comfy.org/workflows): maintained workflow templates
- [ComfyUI examples](https://comfyanonymous.github.io/ComfyUI_examples/): older example workflows
- [Which GPU should I buy?](https://github.com/comfyanonymous/ComfyUI/wiki/Which-GPU-should-I-buy-for-ComfyUI): upstream's GPU recommendations

## Support and community

- [Discord](https://comfy.org/discord): the #help and #feedback channels
- [Matrix space `#comfyui_space:matrix.org`](https://app.element.io/#/room/%23comfyui_space%3Amatrix.org)
- [comfy.org](https://www.comfy.org/)
- Upstream issues: [Comfy-Org/ComfyUI issues](https://github.com/Comfy-Org/ComfyUI/issues)

Please don't report problems with the fork's additions (PAN 2, the Qwen-Image 2.1 prompt sharing, the pinned-memory changes) upstream; upstream doesn't have that code. Check that a problem also happens on upstream ComfyUI before reporting it there.
