---
name: poyo-hailuo-02
description: Hailuo 02 video generation on PoYo / poyo.ai via `https://api.poyo.ai/api/generate/submit`; use for `hailuo-02`, `hailuo-02-pro`, text-to-video, image-to-video, `prompt_optimizer`, and optional end-frame control.
metadata: {"openclaw": {"homepage": "https://docs.poyo.ai/api-manual/video-series/hailuo-02", "requires": {"bins": ["curl"], "env": ["POYO_API_KEY"]}, "primaryEnv": "POYO_API_KEY"}}
---

# PoYo Hailuo 02 Video Generation

Use this skill for Hailuo 02 jobs on PoYo. It covers text-to-video, image-to-video, prompt optimization, and optional end-frame guidance.

## Use When

- The user explicitly asks for `Hailuo 02`, `hailuo-02`, or `hailuo-02-pro`.
- The task is text-to-video or image-to-video.
- The workflow needs `prompt_optimizer` or `end_image_url`.

## Model Selection

- `hailuo-02`: standard generation entry point with documented duration control.
- `hailuo-02-pro`: higher-end variant for users who explicitly want the pro model.

## Key Inputs

- `prompt` is required.
- `image_urls` is for image-to-video.
- `duration` supports `6` and `10` on `hailuo-02`.
- `resolution` supports `512P` and `768P` for documented image-to-video flows.
- `end_image_url` controls the last frame; `prompt_optimizer` enables prompt optimization.

## Execution

- Read `references/api.md` for endpoint details, model ids, key fields, example payloads, and polling notes.
- Use `scripts/submit_hailuo_02.sh` to submit a raw JSON payload from the shell.
- If the user only needs a curl example, adapt the example from `references/api.md` instead of rewriting from scratch.
- After submission, report the `task_id` clearly so follow-up polling is easy.

## Output expectations

When helping with this model family, include:
- chosen model id
- final payload or a concise parameter summary
- whether reference images are involved
- returned `task_id` if a request was actually submitted
- next step: poll status or wait for webhook
