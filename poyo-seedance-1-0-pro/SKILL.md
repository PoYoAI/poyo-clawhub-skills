---
name: poyo-seedance-1-0-pro
description: Seedance 1.0 Pro image-to-video on PoYo / poyo.ai via `https://api.poyo.ai/api/generate/submit`; use for `seedance-1.0-pro`, single-image animation, 5s/10s clips, and 720p/1080p output.
metadata: {"openclaw": {"homepage": "https://docs.poyo.ai/api-manual/video-series/seedance-1.0-pro", "requires": {"bins": ["curl"], "env": ["POYO_API_KEY"]}, "primaryEnv": "POYO_API_KEY"}}
---

# PoYo Seedance 1.0 Pro Image-to-Video

Use this skill for `seedance-1.0-pro` jobs on PoYo. It is a single-image animation workflow rather than a general text-to-video model.

## Use When

- The user explicitly asks for `Seedance 1.0 Pro` or `seedance-1.0-pro`.
- The task is to animate one supplied image into a short clip.
- The workflow needs 5-second or 10-second duration control.

## Core Capability

- `seedance-1.0-pro` is for image-to-video only. Do not route general text-to-video requests here unless they also include the required input image.

## Key Inputs

- `prompt` is required.
- `image_urls` is required and supports one image.
- `duration` supports `5` and `10`.
- `resolution` supports `720p` and `1080p`.

## Execution

- Read `references/api.md` for endpoint details, model ids, key fields, example payloads, and polling notes.
- Use `scripts/submit_seedance_1_0_pro.sh` to submit a raw JSON payload from the shell.
- If the user only needs a curl example, adapt the example from `references/api.md` instead of rewriting from scratch.
- After submission, report the `task_id` clearly so follow-up polling is easy.

## Output expectations

When helping with this model family, include:
- chosen model id
- final payload or a concise parameter summary
- whether reference images are involved
- returned `task_id` if a request was actually submitted
- next step: poll status or wait for webhook
