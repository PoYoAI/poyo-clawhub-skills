# PoYo Wan Animate API Reference

## Endpoint

- Submit task: `https://api.poyo.ai/api/generate/submit`
- Status query: <https://docs.poyo.ai/api-manual/task-management/status>
- Source docs: <https://docs.poyo.ai/api-manual/video-series/wan-animate>
- OpenAPI JSON: <https://docs.poyo.ai/api-manual/video-series/wan-animate.json>

## Auth

Send:

```http
Authorization: Bearer YOUR_API_KEY
Content-Type: application/json
```

Get API keys from <https://poyo.ai/dashboard/api-key>.

Recommended skill env var:

- `POYO_API_KEY`

## Models

- `wan-animate-replace` — character animation from a source image
- `wan-animate-move` — character animation from a source image

## Key input fields

- `model` (string, required) — choose one of the documented model ids
- `callback_url` (string, optional) — Webhook callback URL for result notifications
- `video_url` (string, required) — Source video URL to extract motion from
- `image_urls` (string[], required) — Target image URL to animate (only 1 image allowed)
- `resolution` (string, optional) — Output video resolution options: 480p, 580p, 720p

## Submission example

```bash
curl -sS https://api.poyo.ai/api/generate/submit   -H 'Authorization: Bearer YOUR_API_KEY'   -H 'Content-Type: application/json'   -d '{
  "model": "wan-animate-replace",
  "callback_url": "https://your-domain.com/callback",
  "input": {
    "video_url": "https://example.com/source.mp4",
    "image_urls": [
      "https://example.com/replace.jpg"
    ],
    "resolution": "480p"
  }
}'
```

## Polling notes

- PoYo returns a `task_id` after submission.
- If `callback_url` is present, PoYo sends a POST callback when the task reaches `finished` or `failed`.
- Whether or not callbacks are used, the same unified task status docs apply: <https://docs.poyo.ai/api-manual/task-management/status>.

## Practical guidance

- Respect the documented image count limit: `image_urls` allows up to 1 item(s).
- Use a supported `resolution`: 480p, 580p, 720p.
- Save the returned `task_id` immediately so status polling is straightforward.
