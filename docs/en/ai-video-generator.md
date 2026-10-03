# AI video generator: text to video and image to video online

[← Back to overview](../../README.md) · [Русская версия](../ru/ai-video-generator.md)

The [Problembo AI video generator](https://problembo.com/services/ai-video-generator?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-en-video-intro)
creates short videos from a text prompt, animates photos and controls motion with a first or last
frame. Depending on the model, you get audio, vertical 9:16 output for Reels and Shorts, and up to
1080p.

## Examples

Both clips were generated for this page through the Problembo API.

### Text to video

![Text-to-video AI clip: a small paper boat sails down a rainy cobblestone street at dusk](../../assets/video-generator/ai-video-generator-text-to-video-paper-boat.webp)

**Grok Imagine Video 1.5**, 6 seconds, 720p, with audio.
[Download MP4 with sound](../../assets/video-generator/ai-video-generator-text-to-video-paper-boat.mp4)

*A small paper boat sails down a rain-soaked cobblestone street at dusk, raindrops splashing, warm
street lamps reflecting in puddles, low tracking camera following the boat, cinematic*

### Image to video: animate a picture

| First frame | Result |
| --- | --- |
| ![Source image for image-to-video: red panda astronaut generated with Dream Weaver v3](../../assets/image-generator/ai-image-generator-dream-weaver-v3.webp) | ![Image-to-video AI clip: the red panda astronaut waves at the camera](../../assets/video-generator/ai-video-generator-image-to-video-red-panda.webp) |

**Grok Imagine Video 1.5**, first-frame mode, 6 seconds, 720p, with audio.
[Download MP4 with sound](../../assets/video-generator/ai-video-generator-image-to-video-red-panda.mp4)

*The red panda astronaut slowly floats forward, waves happily at the camera and blinks, tail gently
swaying in zero gravity, soft camera push-in*

## Models

| Model | Workflows | Duration | Max resolution |
| --- | --- | --- | --- |
| Grok Imagine Video 1.5 | Text, first frame, up to 7 reference images | 4–15 s | 720p |
| MomentFlow v5.2 | Text, first and last frames, reference images and videos | 4–30 s | 1080p |
| MomentFlow v5 Fast | Text, frames and references, faster generation | 5–15 s | 720p |
| WildClips v4.4 | First, last or both frames, up to 4 reference images | 5–15 s | 1080p |
| WildClips v4.3 | First, last or both frames | 5–15 s | 1080p |
| WildClips v4.1 | First, last or both frames | 5–15 s | 1080p |

Every model above generates audio and supports 16:9 and 9:16. They require paid balance. The catalog changes over time; the
[video generator form](https://problembo.com/services/ai-video-generator?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-en-video-models)
shows current models and settings. Additional 18+ models are available after age confirmation.

## Modes

- **Text to video**: describe the scene, characters, action, lighting and camera.
- **Image to video**: upload a starting frame and describe the motion.
- **First and last frames**: control the start and the end of a transition.
- **Reference media**: guide the result with images or videos on compatible models.
- **Reels and Shorts**: choose 9:16 on a model that supports it.

## How to create an AI video

1. Choose a model and a mode.
2. Describe the scene, the camera movement, the action, the lighting and the style.
3. Sign in, pick duration, format, resolution and audio if the model offers them.
4. Check the exact price, start the task and download the video. Problembo does not add a visible
   watermark.

Frames and reference images: JPG, PNG and WebP up to about 15 MB. Reference videos: MP4, MOV and
WebM up to 100 MB on compatible models.

## Prices

No subscription: you pay for each generation and see the price before launch. Commercial use is
allowed for videos generated with paid funds, subject to third-party rights and the model terms.

- [Open the AI video generator](https://problembo.com/services/ai-video-generator?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-en-video-cta)
- [Pricing](https://problembo.com/price?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-en-video-price)
- [Generate videos through the API](api.md) (`video-gen` contract)
