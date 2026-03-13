# PoYo Kling 2 6 API Reference

## Endpoint

- Submit task: `https://api.poyo.ai/api/generate/submit`
- Status query: <https://docs.poyo.ai/api-manual/task-management/status>
- Source docs: <https://docs.poyo.ai/api-manual/video-series/kling-2-6>
- OpenAPI JSON: <https://docs.poyo.ai/api-manual/video-series/kling-2-6.json>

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

- `kling-2.6` — general generation with this model variant

## Key input fields

- `model` (string, required) — choose one of the documented model ids
- `callback_url` (string, optional) — Webhook callback URL for result notifications
- `sound` (boolean, required) — When true: generated video contains sound
- `prompt` (string, required) — Generation prompt describing the desired output
- `image_urls` (string[], optional) — Reference image URLs (for image-to-video)
- `duration` (integer, required) — Video duration in seconds options: 5, 10
- `aspect_ratio` (string, required) — Video aspect ratio (text-to-video only) options: 1:1, 16:9, 9:16

## Submission example

```bash
curl -sS https://api.poyo.ai/api/generate/submit   -H 'Authorization: Bearer YOUR_API_KEY'   -H 'Content-Type: application/json'   -d '{
  "model": "kling-2.6",
  "callback_url": "https://your-domain.com/callback",
  "input": {
    "prompt": "A young woman walking through a bustling city street, talking on her phone with a cheerful expression",
    "sound": true,
    "aspect_ratio": "16:9",
    "duration": 5
  }
}'
```

## Polling notes

- PoYo returns a `task_id` after submission.
- If `callback_url` is present, PoYo sends a POST callback when the task reaches `finished` or `failed`.
- Whether or not callbacks are used, the same unified task status docs apply: <https://docs.poyo.ai/api-manual/task-management/status>.

## Practical guidance

- Use `image_urls` only when the task genuinely depends on reference imagery.
- Pick duration deliberately: available values are 5, 10.
- Match aspect ratio to the destination surface: 1:1, 16:9, 9:16.
- Save the returned `task_id` immediately so status polling is straightforward.
