---
name: poyo-gpt-image-1-5
description: GPT Image 1.5 generation and editing on PoYo / poyo.ai via `https://api.poyo.ai/api/generate/submit`; use for `gpt-image-1.5`, `gpt-image-1.5-edit`, text-to-image, masked edits with `mask_url`, and small-batch image output.
metadata: {"openclaw": {"homepage": "https://docs.poyo.ai/api-manual/image-series/gpt-image-1.5", "requires": {"bins": ["curl"], "env": ["POYO_API_KEY"]}, "primaryEnv": "POYO_API_KEY"}}
---

# PoYo GPT Image 1.5 Generation and Editing

Use this skill for GPT Image 1.5 jobs on PoYo. It covers prompt-based generation, image editing, and payload setup for `gpt-image-1.5` and `gpt-image-1.5-edit`.

## Use When

- The user explicitly mentions `GPT Image 1.5`, `gpt-image-1.5`, or `gpt-image-1.5-edit`.
- The task is text-to-image, masked editing, or small-batch generation.
- The workflow needs `mask_url` or simple output count control.

## Model Selection

- `gpt-image-1.5`: standard generation and small-batch output.
- `gpt-image-1.5-edit`: edit, repaint, or patch supplied images.

## Key Inputs

- `prompt` is the primary input unless a full payload is already provided.
- `image_urls` and `mask_url` are only for edit workflows.
- `size` supports `1:1`, `2:3`, `3:2`.
- `n` controls output count from `1` to `4`.

## Execution

- Read `references/api.md` for endpoint details, model ids, key fields, example payloads, and polling notes.
- Use `scripts/submit_gpt_image_1_5.sh` to submit a raw JSON payload from the shell.
- If the user only needs a curl example, adapt the example from `references/api.md` instead of rewriting from scratch.
- After submission, report the `task_id` clearly so follow-up polling is easy.

## Output expectations

When helping with this model family, include:
- chosen model id
- final payload or a concise parameter summary
- whether reference images are involved
- returned `task_id` if a request was actually submitted
- next step: poll status or wait for webhook
