---
name: poyo-veo-3-1
description: Veo 3.1 video generation on PoYo / poyo.ai via `https://api.poyo.ai/api/generate/submit`; use for `veo3.1-fast`, `veo3.1-quality`, frame-conditioned video, reference-image video, fixed 8s output, and 720p/1080p/4k resolution.
metadata: {"openclaw": {"homepage": "https://docs.poyo.ai/api-manual/video-series/veo-3-1", "requires": {"bins": ["curl"], "env": ["POYO_API_KEY"]}, "primaryEnv": "POYO_API_KEY"}}
---

# PoYo Veo 3.1 Video Generation

Use this skill for Veo 3.1 jobs on PoYo. It fits frame-conditioned video, reference-image video, and higher-resolution output.

## Use When

- The user explicitly asks for `Veo 3.1`, `veo3.1-fast`, or `veo3.1-quality`.
- The task depends on start-frame / end-frame guidance or reference-image video.
- The workflow needs explicit `resolution` or `generation_type` control.

## Model Selection

- `veo3.1-fast`: speed-first variant.
- `veo3.1-quality`: quality-first variant.

## Key Inputs

- `prompt` is required.
- `image_urls` supports up to 3 images.
- `duration` is fixed at `8`.
- `aspect_ratio` supports `16:9` and `9:16`.
- `resolution` supports `720p`, `1080p`, `4k`; `generation_type` supports `frame` and `reference`.

## Execution

- Read `references/api.md` for endpoint details, model ids, key fields, example payloads, and polling notes.
- Use `scripts/submit_veo_3_1.sh` to submit a raw JSON payload from the shell.
- If the user only needs a curl example, adapt the example from `references/api.md` instead of rewriting from scratch.
- After submission, report the `task_id` clearly so follow-up polling is easy.

## Output expectations

When helping with this model family, include:
- chosen model id
- final payload or a concise parameter summary
- whether reference images are involved
- returned `task_id` if a request was actually submitted
- next step: poll status or wait for webhook
