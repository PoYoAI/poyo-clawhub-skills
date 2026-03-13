---
name: poyo-nano-banana
description: Nano Banana image generation and editing on PoYo / poyo.ai via `https://api.poyo.ai/api/generate/submit`; use for `nano-banana`, `nano-banana-edit`, text-to-image, reference-image editing, and wide or tall aspect ratios.
metadata: {"openclaw": {"homepage": "https://docs.poyo.ai/api-manual/image-series/nano-banana", "requires": {"bins": ["curl"], "env": ["POYO_API_KEY"]}, "primaryEnv": "POYO_API_KEY"}}
---

# PoYo Nano Banana Image Generation and Editing

Use this skill for Nano Banana jobs on PoYo. It covers standard generation and edit flows across a broad set of aspect ratios.

## Use When

- The user explicitly asks for `Nano Banana`, `nano-banana`, or `nano-banana-edit`.
- The task is text-to-image or editing with supplied images.
- The request needs very wide or very tall aspect ratios such as `21:9` or `9:16`.

## Model Selection

- `nano-banana`: standard generation.
- `nano-banana-edit`: edit or repaint supplied images.

## Key Inputs

- `prompt` is required.
- `image_urls` is for edit workflows.
- `size` supports `1:1`, `2:3`, `3:2`, `3:4`, `4:3`, `4:5`, `5:4`, `9:16`, `16:9`, `21:9`.

## Execution

- Read `references/api.md` for endpoint details, model ids, key fields, example payloads, and polling notes.
- Use `scripts/submit_nano_banana.sh` to submit a raw JSON payload from the shell.
- If the user only needs a curl example, adapt the example from `references/api.md` instead of rewriting from scratch.
- After submission, report the `task_id` clearly so follow-up polling is easy.

## Output expectations

When helping with this model family, include:
- chosen model id
- final payload or a concise parameter summary
- whether reference images are involved
- returned `task_id` if a request was actually submitted
- next step: poll status or wait for webhook
