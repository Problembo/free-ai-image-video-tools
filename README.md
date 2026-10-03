<p align="center">
  <a href="https://problembo.com/?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-en-logo">
    <img src="assets/brand/problembo-logo.png" alt="Problembo logo" width="250">
  </a>
</p>

<h1 align="center">Free AI Image, Anime & Video Generator — Problembo</h1>

<p align="center">
  <b>English</b> · <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/daily%20bonus-up%20to%20%240.60-f59e0b" alt="Daily bonus up to $0.60">
  <img src="https://img.shields.io/badge/subscription-none-2563eb" alt="No subscription">
  <img src="https://img.shields.io/badge/watermark-none-2563eb" alt="No watermark">
  <img src="https://img.shields.io/badge/REST%20API-available-16a34a" alt="REST API available">
</p>

[Problembo](https://problembo.com/?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-en-intro)
is an online AI workshop: an image generator, an anime generator, a video generator, an AI photo
editor, an image upscaler and a file converter in one account with one balance. It works in the
browser, and the same services are available through a REST API.

**Every signed-in user can restore a free bonus balance of up to $0.60 every day** and spend it on
the models marked as bonus-eligible: roughly a dozen photo edits or several image generations a day
without paying anything. Beyond the bonus, you pay per run, see the exact price before launch, and
never buy a subscription.

![AI images generated with Problembo: Nano Banana 2, Grok Imagine 2, OpenAI Image 2.5, Midjourney 8.2, Dream Weaver v3, PhotoStab v3 Ultra and ImageGPT v3](assets/problembo-ai-image-generator-showcase.webp)

<sub>All images in this repository were generated or edited in Problembo. Prompts and models are
listed on the service pages.</sub>

## Services

| Service | What it does | Daily bonus | Details | Open |
| --- | --- | --- | --- | --- |
| AI image generator | Photos, illustrations, posters and product shots from a text prompt; 1K–4K on selected models | Selected models | [docs](docs/en/ai-image-generator.md) | [Try it](https://problembo.com/services/ai-image-generator?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-en-table-image-generator) |
| AI anime generator | Anime characters, manga panels and illustrations, styles and references | Most models | [docs](docs/en/anime-generator.md) | [Try it](https://problembo.com/services/anime-generator?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-en-table-anime-generator) |
| AI video generator | Text to video, image to video, first and last frame control, audio on selected models | — | [docs](docs/en/ai-video-generator.md) | [Try it](https://problembo.com/services/ai-video-generator?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-en-table-video-generator) |
| AI photo editor | Describe the edit in words: replace the background, remove people, change clothes or season | Selected models | [docs](docs/en/ai-photo-editor.md) | [Try it](https://problembo.com/services/ai-photo-editor?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-en-table-photo-editor) |
| AI image upscaler | Enlarge photos up to 6×, reduce noise, blur and JPEG artifacts | Selected models | [docs](docs/en/image-upscale.md) | [Try it](https://problembo.com/services/image-ai-upscale?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-en-table-upscale) |
| File converter | HEIC/WebP to JPG, MOV to MP4, video to MP3, images to PDF, audio and video to text | All operations | [docs](docs/en/file-converter.md) | [Try it](https://problembo.com/services/file-converter?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-en-table-file-converter) |
| REST API | One token and one balance for image, video, audio and editing services | Paid balance | [docs](docs/en/api.md) | [API](https://problembo.com/api?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-en-table-api) |

The full catalog also includes text to speech, AI music, face swap, background and object removal,
virtual try-on, video enhancement and LoRA training:
[all services](https://problembo.com/services?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-en-all-services).

## Examples

### AI video: text to video and image to video

| Text to video | Image to video |
| --- | --- |
| ![Text-to-video AI clip: a paper boat sailing down a rainy cobblestone street](assets/video-generator/ai-video-generator-text-to-video-paper-boat.webp) | ![Image-to-video AI clip: a red panda astronaut waving in a space station](assets/video-generator/ai-video-generator-image-to-video-red-panda.webp) |
| Grok Imagine Video 1.5, 6 s, 720p. [MP4 with sound](assets/video-generator/ai-video-generator-text-to-video-paper-boat.mp4) | Grok Imagine Video 1.5 animating a Dream Weaver v3 image. [MP4 with sound](assets/video-generator/ai-video-generator-image-to-video-red-panda.mp4) |

### AI photo editor: one sentence instead of Photoshop

![AI photo editor before and after: office background replaced with a sunset beach](assets/photo-editor/ai-photo-editor-replace-background.webp)

> “Replace the background with a seashore at sunset. Keep the woman, her pose, face, and clothes
> unchanged.” — Nano Banana 2

![AI photo editor before and after: product photo of an orange lantern placed into a night campsite](assets/photo-editor/ai-photo-editor-product-scene.webp)

> “Place this exact orange lantern on a mossy rock at a forest campsite at night, the lantern is
> switched on and glowing warmly.” — Nano Banana 2

More edits: [AI photo editor page](docs/en/ai-photo-editor.md).

### AI anime generator

![Anime art generated with WaifuStudio v2.6, Anime XL v9, Animake v1.1, Velvet Render v5 and Manga Master v4](assets/problembo-ai-anime-generator-showcase.webp)

### AI image upscaler: 320 px → 1280 px

![AI upscale before and after: 320 px vintage car enlarged 4x with Hyper Upscale v5 Realism](assets/image-upscale/image-upscale-hyper-upscale-v5-realism.webp)

## How the free daily bonus works

- Sign in with email or Google. No card is required.
- Once per UTC day, restore your bonus balance up to **$0.60** on the
  [Daily bonus page](https://problembo.com/account/bonus?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-en-bonus).
  Recent paying users receive it automatically.
- The bonus is spent on models marked as bonus-eligible. For example, $0.60 covers roughly 12–15
  edits with ImageGPT v2 or v3.5 in the photo editor. Every file-converter operation accepts it.
- It is not an unlimited free tier: when a model requires paid funds, the form says so before launch.

## Pay for results, not a subscription

- Each run has its own price, shown before you press the button.
- One balance for every tool, in the browser and through the API.
- No watermark is added to results, and the interface has no third-party ads.
- Commercial use is allowed for results generated with paid funds, subject to third-party rights and
  the model terms.

Current prices: [pricing page](https://problembo.com/price?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-en-price).

## API access

All main media services are available through one REST API: submit a task, poll its status and
download the result.

```bash
curl -X POST https://problembo.com/apis/v1/client/image-gen/tasks \
  -H "Authorization: Bearer $PROBLEMBO_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"modelId": "nano-banana-2-generate", "prompt": "A ceramic coffee cup on a walnut table, soft window light", "imageCount": 1, "resolution": "1K"}'
```

Python example, the list of services and the polling flow: [API guide](docs/en/api.md). Official
documentation:
[problembo.com/docs/dev](https://problembo.com/docs/dev?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-en-api-docs).

Some models are available only to adults after age confirmation in the profile.

## Links

- Website: [problembo.com](https://problembo.com/?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-en-footer)
- API: [problembo.com/api](https://problembo.com/api?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-en-footer-api)
- Pricing and bonus terms: [problembo.com/price](https://problembo.com/price?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-en-footer-price)
