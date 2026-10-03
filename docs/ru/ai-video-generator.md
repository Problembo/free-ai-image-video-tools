# Генератор видео нейросетью: видео из текста и из фото онлайн

[← К обзору](../../README.ru.md) · [English version](../en/ai-video-generator.md)

[Генератор видео Problembo](https://problembo.com/ru/services/ai-video-generator?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-ru-video-intro)
создаёт короткие ролики по текстовому описанию, оживляет фото и управляет движением через первый и
последний кадр. В зависимости от модели доступны звук, вертикальный формат 9:16 для Reels и Shorts
и разрешение до 1080p.

## Примеры

Оба ролика сгенерированы для этой страницы через API Problembo.

### Видео из текста

![Видео из текста нейросетью: бумажный кораблик плывёт по дождливой мощёной улице в сумерках](../../assets/video-generator/ai-video-generator-text-to-video-paper-boat.webp)

**Grok Imagine Video 1.5**, 6 секунд, 720p, со звуком.
[Скачать MP4 со звуком](../../assets/video-generator/ai-video-generator-text-to-video-paper-boat.mp4)

*A small paper boat sails down a rain-soaked cobblestone street at dusk, raindrops splashing, warm
street lamps reflecting in puddles, low tracking camera following the boat, cinematic*

### Видео из фото: оживить картинку

| Первый кадр | Результат |
| --- | --- |
| ![Исходная картинка: красная панда-астронавт, созданная в Dream Weaver v3](../../assets/image-generator/ai-image-generator-dream-weaver-v3.webp) | ![Оживлённая картинка: панда-астронавт машет в камеру](../../assets/video-generator/ai-video-generator-image-to-video-red-panda.webp) |

**Grok Imagine Video 1.5**, режим первого кадра, 6 секунд, 720p, со звуком.
[Скачать MP4 со звуком](../../assets/video-generator/ai-video-generator-image-to-video-red-panda.mp4)

*The red panda astronaut slowly floats forward, waves happily at the camera and blinks, tail gently
swaying in zero gravity, soft camera push-in*

## Модели

| Модель | Сценарии | Длительность | Макс. разрешение |
| --- | --- | --- | --- |
| Grok Imagine Video 1.5 | Текст, первый кадр, до 7 референсов | 4–15 с | 720p |
| MomentFlow v5.2 | Текст, первый и последний кадры, референсы-картинки и видео | 4–30 с | 1080p |
| MomentFlow v5 Fast | Текст, кадры и референсы, быстрая генерация | 5–15 с | 720p |
| WildClips v4.4 | Первый, последний или оба кадра, до 4 референсов | 5–15 с | 1080p |
| WildClips v4.3 | Первый, последний или оба кадра | 5–15 с | 1080p |
| WildClips v4.1 | Первый, последний или оба кадра | 5–15 с | 1080p |

Все модели в таблице генерируют звук и поддерживают форматы 16:9 и 9:16. Они работают с оплаченным
балансом. Каталог меняется: актуальные модели и настройки —
[в форме генератора](https://problembo.com/ru/services/ai-video-generator?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-ru-video-models).
Дополнительные модели 18+ доступны после подтверждения возраста.

## Режимы

- **Видео из текста**: опишите сцену, персонажей, действие, свет и камеру.
- **Видео из фото**: загрузите стартовый кадр и опишите движение.
- **Первый и последний кадр**: задайте начало и конец перехода.
- **Референсы**: направляйте результат картинками или видео у совместимых моделей.
- **Reels и Shorts**: выберите 9:16 у модели с его поддержкой.

## Как создать видео

1. Выберите модель и режим.
2. Опишите сцену, движение камеры, действие, свет и стиль.
3. Войдите и задайте длительность, формат, разрешение и звук, если модель их поддерживает.
4. Проверьте точную цену, запустите задачу и скачайте ролик. Problembo не добавляет видимый
   водяной знак.

Кадры и референсы: JPG, PNG и WebP до 15 МБ. Видео-референсы: MP4, MOV и WebM до 100 МБ у
совместимых моделей.

## Цены

Подписки нет: вы платите за каждую генерацию и видите цену до запуска. Коммерческое использование
разрешено для роликов, оплаченных с оплаченного баланса, с учётом прав третьих лиц и условий модели.

- [Открыть генератор видео](https://problembo.com/ru/services/ai-video-generator?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-ru-video-cta)
- [Цены](https://problembo.com/ru/price?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-ru-video-price)
- [Генерация видео через API](api.md) (контракт `video-gen`)
