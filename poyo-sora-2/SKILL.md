---
name: poyo-sora-2
description: Sora 2 video generation on PoYo / poyo.ai via `https://api.poyo.ai/api/generate/submit`; use for `sora-2`, `sora-2-private`, text-to-video, image-to-video, 10s/15s clips, style presets, and storyboard control.
metadata: {"openclaw":{"homepage":"https://docs.poyo.ai/api-manual/video-series/sora-2","requires":{"bins":["curl"],"env":["POYO_API_KEY"]},"primaryEnv":"POYO_API_KEY"}}
---

# PoYo Sora 2 Video Generation

Use this skill for Sora 2 jobs on PoYo. It covers standard Sora text-to-video and image-to-video flows with `style` and `storyboard` control.

## Use When

- The user explicitly asks for `Sora 2`, `sora-2`, or `sora-2-private`.
- The task is a 10-second or 15-second text-to-video or image-to-video clip.
- The workflow needs `style` presets or `storyboard`.

## Model Selection

- `sora-2`: standard-quality entry point.
- `sora-2-private`: use only when the user explicitly wants the private variant or depends on that model id.

## Key Inputs

- `prompt` is required.
- `image_urls` is only for image-to-video and supports one image.
- `duration` supports `10` and `15`.
- `aspect_ratio` supports `16:9` and `9:16`.
- `style` supports `thanksgiving`, `comic`, `news`, `selfie`, `nostalgic`, `anime`; `storyboard` is optional.

## Execution

- Read `references/api.md` for payload fields, examples, and polling notes.
- Use `scripts/submit_sora_2.sh` to submit a task from the shell when direct API execution is appropriate.
- If the user needs a raw curl example, adapt one from `references/api.md`.
- After submission, report the `task_id` clearly so follow-up polling is easy.

## Output expectations

When helping with a Sora 2 task, include:
- chosen model
- whether the request is text-to-video or image-to-video
- final payload or summarized parameters
- returned `task_id` if the request was actually submitted
- next step: poll status or wait for webhook
