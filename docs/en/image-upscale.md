# Free AI image upscaler: enlarge photos and improve quality online

[← Back to overview](../../README.md) · [Русская версия](../ru/image-upscale.md)

The [Problembo AI image upscaler](https://problembo.com/services/image-ai-upscale?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-en-upscale-intro)
increases resolution and reduces noise, blur and JPEG artifacts. It works for portraits, product
photos, scans, compressed pictures and AI-generated images. Four of the eight models accept the free
daily bonus.

## Before and after

Each example is a 320 × 320 px source enlarged 4× to 1280 × 1280 px. The crops show the same area:
the original is resized with a standard Lanczos filter, the result is the AI output.

### Hyper Upscale v5 Realism

![AI upscale before and after: 320 px vintage car enlarged 4x with Hyper Upscale v5 Realism](../../assets/image-upscale/image-upscale-hyper-upscale-v5-realism.webp)

### Hyper Upscale v5 Creative

![AI upscale before and after: blurry 320 px portrait restored 4x with Hyper Upscale v5 Creative](../../assets/image-upscale/image-upscale-hyper-upscale-v5-creative.webp)

Creative generates new detail. It can change faces and objects rather than simply sharpen them.

### Pic Refiner v2.1 — works with the daily bonus

![AI upscale before and after: 320 px beach portrait enlarged 4x with Pic Refiner v2.1](../../assets/image-upscale/image-upscale-pic-refiner-v2.webp)

## Models

| Model | Best for | Scale | Daily bonus |
| --- | --- | --- | --- |
| Hyper Upscale v5 Realism | Restoration with natural-looking detail | 1×, 2×, 4×, 6× | Paid only |
| Hyper Upscale v5 Creative | Generating detail for damaged or AI-made images | 1×, 2×, 4×, 6× | Paid only |
| Hyper Upscale v4 | General restoration and upscaling | Automatic | Yes |
| Hyper Upscale v3.5 | Low-resolution images, adjustable creativity | Automatic | Paid only |
| Pic Refiner | Portraits, noise reduction, photo refinement | Automatic | Yes |
| Pic Refiner v2.1 | Enlarging an image | 1×, 2×, 3×, 4× | Yes |
| Pic Refiner v3 | Automatic analysis and balanced enhancement | Automatic | Paid only |
| Simple | General upscaling and compression artifacts | Automatic | Yes |

## How to upscale an image

1. Sign in and upload one or several images (up to 20 per run, Hyper Upscale v3.5 takes one).
2. Choose a model and a scale factor if the model has one. Check the quoted price.
3. Start processing, compare the result with the original and download it without a watermark.

Supported files: JPG, JPEG, PNG, WebP, AVIF, HEIC and HEIF up to about 15 MB, with width plus height
between 512 and 18,000 pixels.

## What to expect

Upscaling reduces noise and blur, but it cannot reliably recover details that were never captured.
Heavy motion blur and strong compression limit the result. Check faces, lettering and fine textures
against the original, and try one representative image before a batch.

## Free use and prices

No subscription; each run is priced before launch. The bonus balance can be restored up to
**$0.60 once per UTC day** and works with Pic Refiner, Pic Refiner v2.1, Hyper Upscale v4 and Simple.

- [Open the AI image upscaler](https://problembo.com/services/image-ai-upscale?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-en-upscale-cta)
- [Pricing and bonus terms](https://problembo.com/price?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-en-upscale-price)
- [Upscale images through the API](api.md) (`image-upscale` contract)
