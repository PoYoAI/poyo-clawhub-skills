---
name: poyo-seedance-1-5-pro
description: Seedance 1.5 Pro image-to-video on PoYo / poyo.ai via `https://api.poyo.ai/api/generate/submit`; use for `seedance-1.5-pro`, 4s/8s/12s clips, optional audio, fixed-lens control, and broad aspect ratio support.
metadata: {"openclaw": {"homepage": "https://docs.poyo.ai/api-manual/video-series/seedance-1-5-pro", "requires": {"bins": ["curl"], "env": ["POYO_API_KEY"]}, "primaryEnv": "POYO_API_KEY"}}
---

# PoYo Seedance 1.5 Pro Image-to-Video

Use this skill for `seedance-1.5-pro` jobs on PoYo. It fits longer image-to-video clips, wider aspect-ratio control, and optional audio generation.

## Use When

- The user explicitly asks for `Seedance 1.5 Pro` or `seedance-1.5-pro`.
- The task is image-to-video with 4-second, 8-second, or 12-second duration.
- The workflow needs `generate_audio`, `fixed_lens`, or broader aspect-ratio support.

## Core Capability

- `seedance-1.5-pro` is an image-to-video model. It can use one image as a start frame or two images as start and end frames.

## Key Inputs

- `prompt`, `duration`, and `aspect_ratio` are required.
- `image_urls` supports one or two images.
- `duration` supports `4`, `8`, `12`.
- `aspect_ratio` supports `1:1`, `21:9`, `4:3`, `3:4`, `16:9`, `9:16`.
- `resolution` supports `480p`, `720p`, `1080p`; `fixed_lens` and `generate_audio` are optional.

## Execution

- Read `references/api.md` for endpoint details, model ids, key fields, example payloads, and polling notes.
- Use `scripts/submit_seedance_1_5_pro.sh` to submit a raw JSON payload from the shell.
- If the user only needs a curl example, adapt the example from `references/api.md` instead of rewriting from scratch.
- After submission, report the `task_id` clearly so follow-up polling is easy.

## Output expectations

When helping with this model family, include:
- chosen model id
- final payload or a concise parameter summary
- whether reference images are involved
- returned `task_id` if a request was actually submitted
- next step: poll status or wait for webhook
