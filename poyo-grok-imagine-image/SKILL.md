---
name: poyo-grok-imagine-image
description: Grok Imagine Image on PoYo / poyo.ai via `https://api.poyo.ai/api/generate/submit`; use for `grok-imagine-image`, text-to-image, and single-reference image-to-image with flexible aspect ratios.
metadata: {"openclaw": {"homepage": "https://docs.poyo.ai/api-manual/image-series/grok-imagine-image", "requires": {"bins": ["curl"], "env": ["POYO_API_KEY"]}, "primaryEnv": "POYO_API_KEY"}}
---

# PoYo Grok Imagine Image Generation

Use this skill for `grok-imagine-image` jobs on PoYo. It fits prompt-based generation and one-image guided image-to-image requests.

## Use When

- The user explicitly asks for `Grok Imagine Image` or `grok-imagine-image`.
- The task is text-to-image or single-reference image-to-image.
- The request needs a simple one-model workflow with flexible aspect ratios.

## Core Capability

- `grok-imagine-image` handles both text-to-image and one-image guided image-to-image. Use `image_urls` only when the request depends on a supplied image.

## Key Inputs

- `prompt` is required.
- `image_urls` is required for image-to-image and supports a single image.
- `size` supports `1:1`, `2:3`, `3:2`, `9:16`, `16:9`.

## Execution

- Read `references/api.md` for endpoint details, model ids, key fields, example payloads, and polling notes.
- Use `scripts/submit_grok_imagine_image.sh` to submit a raw JSON payload from the shell.
- If the user only needs a curl example, adapt the example from `references/api.md` instead of rewriting from scratch.
- After submission, report the `task_id` clearly so follow-up polling is easy.

## Output expectations

When helping with this model family, include:
- chosen model id
- final payload or a concise parameter summary
- whether reference images are involved
- returned `task_id` if a request was actually submitted
- next step: poll status or wait for webhook
