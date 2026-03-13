---
name: poyo-sora-2-pro
description: Sora 2 Pro video generation on PoYo / poyo.ai via `https://api.poyo.ai/api/generate/submit`; use for `sora-2-pro`, `sora-2-pro-private`, text-to-video, image-to-video, 15s/25s clips, style presets, and storyboard control.
metadata: {"openclaw": {"homepage": "https://docs.poyo.ai/api-manual/video-series/sora-2-pro", "requires": {"bins": ["curl"], "env": ["POYO_API_KEY"]}, "primaryEnv": "POYO_API_KEY"}}
---

# PoYo Sora 2 Pro Video Generation

Use this skill for Sora 2 Pro jobs on PoYo. It fits longer, higher-end Sora video workflows with text-to-video, image-to-video, `style`, and `storyboard` support.

## Use When

- The user explicitly asks for `Sora 2 Pro`, `sora-2-pro`, or `sora-2-pro-private`.
- The task is a 15-second or 25-second higher-end video clip.
- The workflow needs image-to-video, `style`, or `storyboard` control.

## Model Selection

- `sora-2-pro`: default pro-quality entry point.
- `sora-2-pro-private`: use only when the user explicitly wants the private pro variant.

## Key Inputs

- `prompt` is required.
- `image_urls` is only for image-to-video and supports one image.
- `duration` supports `15` and `25`.
- `aspect_ratio` supports `16:9` and `9:16`.
- `style` supports `thanksgiving`, `comic`, `news`, `selfie`, `nostalgic`, `anime`; `storyboard` is optional.

## Execution

- Read `references/api.md` for endpoint details, model ids, key fields, example payloads, and polling notes.
- Use `scripts/submit_sora_2_pro.sh` to submit a raw JSON payload from the shell.
- If the user only needs a curl example, adapt the example from `references/api.md` instead of rewriting from scratch.
- After submission, report the `task_id` clearly so follow-up polling is easy.

## Output expectations

When helping with this model family, include:
- chosen model id
- final payload or a concise parameter summary
- whether reference images are involved
- returned `task_id` if a request was actually submitted
- next step: poll status or wait for webhook
