---
name: poyo-flux-2
description: FLUX.2 / Flux 2 image generation and image editing on PoYo / poyo.ai via `https://api.poyo.ai/api/generate/submit`; use for `flux-2-pro`, `flux-2-pro-edit`, `flux-2-flex`, `flux-2-flex-edit`, text-to-image, image-to-image, multi-reference editing, and 1K/2K output.
metadata: {"openclaw": {"homepage": "https://docs.poyo.ai/api-manual/image-series/flux-2", "requires": {"bins": ["curl"], "env": ["POYO_API_KEY"]}, "primaryEnv": "POYO_API_KEY"}}
---

# PoYo FLUX.2 Image Generation and Editing

Use this skill for FLUX.2 / Flux 2 jobs on PoYo. It helps choose the right `flux-2-*` model, build the payload, and submit or review requests for `https://api.poyo.ai/api/generate/submit`.

## Use When

- The user explicitly asks for `FLUX.2`, `Flux 2`, `flux-2-pro`, or `flux-2-flex`.
- The task is text-to-image, image-to-image, or reference-based editing with 1K/2K output.
- The request depends on multi-reference control, typography, or precise visual matching.

## Model Selection

- `flux-2-pro`: default high-quality generation.
- `flux-2-pro-edit`: edit or repaint supplied images.
- `flux-2-flex`: general-purpose generation variant.
- `flux-2-flex-edit`: general-purpose edit variant for reference-driven changes.

## Key Inputs

- `model` is required; add `input.prompt` unless the user already supplied a full payload.
- `image_urls` is for reference images or edit flows; up to 8 images.
- `size` supports `1:1`, `4:3`, `3:4`, `16:9`, `9:16`, `3:2`, `2:3`, `auto`.
- `resolution` supports `1K` and `2K`.

## Execution

- Read `references/api.md` for endpoint details, model ids, key fields, example payloads, and polling notes.
- Use `scripts/submit_flux_2.sh` to submit a raw JSON payload from the shell.
- If the user only needs a curl example, adapt the example from `references/api.md` instead of rewriting from scratch.
- After submission, report the `task_id` clearly so follow-up polling is easy.

## Output expectations

When helping with this model family, include:
- chosen model id
- final payload or a concise parameter summary
- whether reference images are involved
- returned `task_id` if a request was actually submitted
- next step: poll status or wait for webhook
