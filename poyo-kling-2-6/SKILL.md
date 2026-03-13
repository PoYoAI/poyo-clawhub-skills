---
name: poyo-kling-2-6
description: Kling 2.6 video generation on PoYo / poyo.ai via `https://api.poyo.ai/api/generate/submit`; use for `kling-2.6`, text-to-video, image-to-video, 5s/10s clips, and optional sound-enabled output.
metadata: {"openclaw": {"homepage": "https://docs.poyo.ai/api-manual/video-series/kling-2-6", "requires": {"bins": ["curl"], "env": ["POYO_API_KEY"]}, "primaryEnv": "POYO_API_KEY"}}
---

# PoYo Kling 2.6 Short Video Generation

Use this skill for `kling-2.6` jobs on PoYo. It fits short text-to-video or image-to-video requests with optional sound.

## Use When

- The user explicitly asks for `Kling 2.6` or `kling-2.6`.
- The task is a 5-second or 10-second clip.
- The workflow needs sound control or simple text-to-video versus image-to-video routing.

## Core Capability

- `kling-2.6` is a single-model video entry point. Use `image_urls` only for image-to-video; otherwise treat it as text-to-video.

## Key Inputs

- `prompt`, `sound`, and `duration` are required.
- `image_urls` is for image-to-video.
- `duration` supports `5` and `10`.
- `aspect_ratio` supports `1:1`, `16:9`, `9:16`.

## Execution

- Read `references/api.md` for endpoint details, model ids, key fields, example payloads, and polling notes.
- Use `scripts/submit_kling_2_6.sh` to submit a raw JSON payload from the shell.
- If the user only needs a curl example, adapt the example from `references/api.md` instead of rewriting from scratch.
- After submission, report the `task_id` clearly so follow-up polling is easy.

## Output expectations

When helping with this model family, include:
- chosen model id
- final payload or a concise parameter summary
- whether reference images are involved
- returned `task_id` if a request was actually submitted
- next step: poll status or wait for webhook
