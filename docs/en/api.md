# Problembo API: one REST API for AI image, video and audio generation

[← Back to overview](../../README.md) · [Русская версия](../ru/api.md)

![Problembo API](../../assets/brand/problembo-api.webp)

The [Problembo API](https://problembo.com/api?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-en-api-intro)
gives programmatic access to the same models as the website: image and anime generation, image
editing, upscaling, video generation, text to speech, music and more. One token and one balance
cover every service. There is no subscription: each task is charged from the paid balance.

## Services

Every service accepts `POST /apis/v1/client/{contractId}/tasks` and returns a `taskId`.

| Service | `contractId` |
| --- | --- |
| AI image generator, anime generator | `image-gen` |
| AI photo editor, image extender | `image-edit` |
| AI video generator | `video-gen` |
| Image upscaling and enhancement | `image-upscale` |
| Video upscaling, FPS boost, stabilization | `video-enhance` |
| Face swap | `face-swap` |
| Background removal | `background-removal` |
| Object removal | `object-removal` |
| Virtual try-on | `virtual-try-on` |
| Text to speech, voice cloning | `tts` |
| Music generation | `music-generation` |
| Image model (LoRA) training | `train-image` |

The request schema of each service is public and does not need a token:
`GET https://problembo.com/apis/v1/client/api-contracts/{contractId}`. The easiest way to get a
ready request body is the **Json for API** button in each service form on the website.

## Quick start

1. Sign in and create a token on the
   [API tokens page](https://problembo.com/account/tokens?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-en-api-tokens).
2. Top up the balance: API tasks are paid from the paid balance.
3. Submit a task, poll `GET /apis/v1/client/operations/{taskId}` until it finishes, and download the
   result.

### curl

```bash
export PROBLEMBO_API_TOKEN="pbo_pat_..."

# 1. Submit
curl -X POST https://problembo.com/apis/v1/client/image-gen/tasks \
  -H "Authorization: Bearer $PROBLEMBO_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "modelId": "nano-banana-2-generate",
    "prompt": "A cozy studio photograph of a ceramic coffee cup on a walnut table, soft morning light",
    "imageCount": 1,
    "aspectRatio": "HORIZONTAL",
    "resolution": "1K"
  }'
# {"taskId":"fd79a005-..."}

# 2. Poll until status is SUCCEEDED, FAILED, TIMED_OUT or CANCELLED
curl https://problembo.com/apis/v1/client/operations/fd79a005-... \
  -H "Authorization: Bearer $PROBLEMBO_API_TOKEN"
```

A finished operation contains temporary download links:

```json
{
  "taskId": "fd79a005-...",
  "taskType": "image_gen",
  "status": "SUCCEEDED",
  "result": {
    "items": [
      { "kind": "IMAGE", "filename": "nano-banana-2.png", "url": "https://..." }
    ]
  }
}
```

### Python

```python
import os
import time

import requests

API = "https://problembo.com/apis/v1/client"
HEADERS = {"Authorization": f"Bearer {os.environ['PROBLEMBO_API_TOKEN']}"}
FINAL = {"SUCCEEDED", "FAILED", "TIMED_OUT", "CANCELLED"}


def run(contract_id: str, payload: dict) -> dict:
    response = requests.post(f"{API}/{contract_id}/tasks", json=payload, headers=HEADERS, timeout=60)
    response.raise_for_status()
    task_id = response.json()["taskId"]
    while True:
        time.sleep(5)
        operation = requests.get(f"{API}/operations/{task_id}", headers=HEADERS, timeout=60).json()
        if operation["status"] in FINAL:
            return operation


operation = run("image-gen", {
    "modelId": "nano-banana-2-generate",
    "prompt": "A product photo of an orange camping lantern on a pale gray background",
    "imageCount": 1,
    "resolution": "1K",
})
for item in operation.get("result", {}).get("items", []):
    print(item["filename"], item["url"])
```

### More request examples

Upscale an image 4× from a public URL:

```json
{
  "modelId": "hyper-upscale-v5-realism",
  "sourceImageFileIds": ["https://example.com/photo.jpg"],
  "upscaleFactor": 4
}
```

Edit a photo with a text prompt (`image-edit`):

```json
{
  "modelId": "nano-banana-2-edit",
  "prompt": "Replace the background with a seashore at sunset. Keep the person unchanged.",
  "sourceImageFileIds": ["https://example.com/portrait.jpg"],
  "resolution": "1K"
}
```

Text to video (`video-gen`):

```json
{
  "modelId": "grok-imagine-video-1.5",
  "prompts": ["A small paper boat sails down a rainy cobblestone street at dusk, cinematic"],
  "videoLength": 6,
  "aspectRatio": "HORIZONTAL_16_9",
  "resolution": "PR_VIDEO_GEN_RESOLUTION_720P",
  "withAudio": true
}
```

Local files are uploaded through presigned URLs; see the
[file upload guide](https://problembo.com/docs/dev/upload-files?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-en-api-upload).
Add an optional `idempotencyKey` to protect against duplicate submissions.

## Why use it

- One API for image, video, audio and editing models instead of several provider accounts.
- One token and one balance; pay per task, no subscription.
- The same models and prices as in the browser, where you can test a request before automating it.
- Public request contracts and examples generated by the website forms.

## Links

- [API overview](https://problembo.com/api?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-en-api-cta)
- [Developer documentation](https://problembo.com/docs/dev?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-en-api-docs)
- [Pricing](https://problembo.com/price?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-en-api-price)

Never commit API tokens to Git; keep them in environment variables or a secret manager.
