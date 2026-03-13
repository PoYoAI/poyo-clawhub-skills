# PoYo Seedance 1 0 Pro API Reference

## Endpoint

- Submit task: `https://api.poyo.ai/api/generate/submit`
- Status query: <https://docs.poyo.ai/api-manual/task-management/status>
- Source docs: <https://docs.poyo.ai/api-manual/video-series/seedance-1.0-pro>
- OpenAPI JSON: <https://docs.poyo.ai/api-manual/video-series/seedance-1.0-pro.json>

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

- `seedance-1.0-pro` — higher-quality or premium jobs

## Key input fields

- `model` (string, required) — choose one of the documented model ids
- `callback_url` (string, optional) — Webhook callback URL for result notifications
- `prompt` (string, required) — Generation prompt describing the desired video animation
- `image_urls` (string[], required) — Reference image URL for video generation (required)
- `duration` (integer, optional) — Video duration in seconds options: 5, 10
- `resolution` (string, optional) — Output video resolution options: 720p, 1080p

## Submission example

```bash
curl -sS https://api.poyo.ai/api/generate/submit   -H 'Authorization: Bearer YOUR_API_KEY'   -H 'Content-Type: application/json'   -d '{
  "model": "seedance-1.0-pro",
  "callback_url": "https://your-domain.com/callback",
  "input": {
    "prompt": "slow zoom, sunset glow",
    "image_urls": [
      "https://example.com/image.jpg"
    ],
    "resolution": "720p",
    "duration": 5
  }
}'
```

## Polling notes

- PoYo returns a `task_id` after submission.
- If `callback_url` is present, PoYo sends a POST callback when the task reaches `finished` or `failed`.
- Whether or not callbacks are used, the same unified task status docs apply: <https://docs.poyo.ai/api-manual/task-management/status>.

## Practical guidance

- Respect the documented image count limit: `image_urls` allows up to 1 item(s).
- Pick duration deliberately: available values are 5, 10.
- Use a supported `resolution`: 720p, 1080p.
- Save the returned `task_id` immediately so status polling is straightforward.
