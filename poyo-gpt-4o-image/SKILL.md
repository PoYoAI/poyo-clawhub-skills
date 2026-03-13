---
name: poyo-gpt-4o-image
description: GPT-4o Image generation and editing on PoYo / poyo.ai via `https://api.poyo.ai/api/generate/submit`; use for `gpt-4o-image`, `gpt-4o-image-edit`, text-to-image, masked edits with `mask_url`, and small-batch image output.
metadata: {"openclaw": {"homepage": "https://docs.poyo.ai/api-manual/image-series/gpt-4o-image", "requires": {"bins": ["curl"], "env": ["POYO_API_KEY"]}, "primaryEnv": "POYO_API_KEY"}}
---

# PoYo GPT-4o Image Generation and Editing

Use this skill for GPT-4o Image jobs on PoYo. It covers prompt-driven generation, image editing, and payload setup for `gpt-4o-image` and `gpt-4o-image-edit`.

## Use When

- The user explicitly mentions `GPT-4o Image`, `gpt-4o-image`, or `gpt-4o-image-edit`.
- The task is text-to-image, masked editing, or small-batch generation.
- The workflow needs `mask_url` or simple output count control.

## Model Selection

- `gpt-4o-image`: standard generation and small-batch output.
- `gpt-4o-image-edit`: edit, repaint, or patch supplied images.

## Key Inputs

- `prompt` is the primary input unless a full payload is already provided.
- `image_urls` and `mask_url` are only for edit workflows.
- `size` supports `1:1`, `2:3`, `3:2`.
- `n` controls output count from `1` to `4`.

## Execution

- Read `references/api.md` for endpoint details, model ids, key fields, example payloads, and polling notes.
- Use `scripts/submit_gpt_4o_image.sh` to submit a raw JSON payload from the shell.
- If the user only needs a curl example, adapt the example from `references/api.md` instead of rewriting from scratch.
- After submission, report the `task_id` clearly so follow-up polling is easy.

## Output expectations

When helping with this model family, include:
- chosen model id
- final payload or a concise parameter summary
- whether reference images are involved
- returned `task_id` if a request was actually submitted
- next step: poll status or wait for webhook
