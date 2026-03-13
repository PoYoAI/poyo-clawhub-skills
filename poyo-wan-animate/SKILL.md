---
name: poyo-wan-animate
description: Wan Animate motion transfer and character animation on PoYo / poyo.ai via `https://api.poyo.ai/api/generate/submit`; use for `wan-animate-replace`, `wan-animate-move`, source-video motion transfer, and target-image animation.
metadata: {"openclaw": {"homepage": "https://docs.poyo.ai/api-manual/video-series/wan-animate", "requires": {"bins": ["curl"], "env": ["POYO_API_KEY"]}, "primaryEnv": "POYO_API_KEY"}}
---

# PoYo Wan Animate Character Animation

Use this skill for Wan Animate jobs on PoYo. It transfers motion from a source video onto a target character image.

## Use When

- The user explicitly asks for `Wan Animate`, `wan-animate-replace`, or `wan-animate-move`.
- The task is to transfer motion from a source video onto a target image.
- The workflow must distinguish between replacement-style and movement-style animation.

## Model Selection

- `wan-animate-replace`: replacement-oriented animation workflow.
- `wan-animate-move`: movement-oriented animation workflow.

## Key Inputs

- `video_url` is required and provides the source motion.
- `image_urls` is required, supports one image, and provides the target character.
- `resolution` supports `480p`, `580p`, `720p`.

## Execution

- Read `references/api.md` for endpoint details, model ids, key fields, example payloads, and polling notes.
- Use `scripts/submit_wan_animate.sh` to submit a raw JSON payload from the shell.
- If the user only needs a curl example, adapt the example from `references/api.md` instead of rewriting from scratch.
- After submission, report the `task_id` clearly so follow-up polling is easy.

## Output expectations

When helping with this model family, include:
- chosen model id
- final payload or a concise parameter summary
- whether reference images are involved
- returned `task_id` if a request was actually submitted
- next step: poll status or wait for webhook
