---
name: poyo-z-image
description: Z-Image text-to-image generation on PoYo / poyo.ai via `https://api.poyo.ai/api/generate/submit`; use for `z-image`, direct prompt-based image generation, and lightweight aspect-ratio control.
metadata: {"openclaw": {"homepage": "https://docs.poyo.ai/api-manual/image-series/z-image", "requires": {"bins": ["curl"], "env": ["POYO_API_KEY"]}, "primaryEnv": "POYO_API_KEY"}}
---

# PoYo Z-Image Generation

Use this skill for `z-image` jobs on PoYo. It is a lightweight text-to-image workflow with simple aspect-ratio control.

## Use When

- The user explicitly asks for `Z-Image` or `z-image`.
- The task is direct text-to-image generation without edit flows.
- The workflow only needs a lightweight payload plus basic aspect-ratio control.

## Core Capability

- `z-image` is a single-model text-to-image entry point. Do not use it for edit, multi-reference, or image-to-image workflows.

## Key Inputs

- `prompt` is required.
- `size` is required and supports `1:1`, `4:3`, `3:4`, `16:9`, `9:16`.

## Execution

- Read `references/api.md` for endpoint details, model ids, key fields, example payloads, and polling notes.
- Use `scripts/submit_z_image.sh` to submit a raw JSON payload from the shell.
- If the user only needs a curl example, adapt the example from `references/api.md` instead of rewriting from scratch.
- After submission, report the `task_id` clearly so follow-up polling is easy.

## Output expectations

When helping with this model family, include:
- chosen model id
- final payload or a concise parameter summary
- whether reference images are involved
- returned `task_id` if a request was actually submitted
- next step: poll status or wait for webhook
