# Бесплатный генератор изображений нейросетью: Nano Banana 2, Midjourney 8.2, Grok Imagine и другие

[← К обзору](../../README.ru.md) · [English version](../en/ai-image-generator.md)

[Генератор изображений Problembo](https://problembo.com/ru/services/ai-image-generator?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-ru-image-generator-intro)
создаёт фотографии, иллюстрации, постеры и предметную съёмку по текстовому описанию. Вы выбираете
модель, соотношение сторон, разрешение и число вариантов, а точная цена видна до запуска. Часть
моделей можно использовать бесплатно за счёт ежедневного бонуса до $0.60.

## Примеры

Все картинки ниже сгенерированы для этой страницы через API Problembo. Промпты оставлены на
английском, как их отправляли в модель.

| | |
| --- | --- |
| ![Картинка нейросети: керамическая чашка кофе и открытый блокнот на деревянном столе](../../assets/image-generator/ai-image-generator-nano-banana-2.webp) | ![Картинка нейросети: дождливая неоновая улица Токио ночью](../../assets/image-generator/ai-image-generator-grok-imagine-2.webp) |
| **Nano Banana 2**, 1K. *A cozy studio photograph of a ceramic coffee cup on a walnut table next to an open notebook, soft morning window light, warm neutral colors, shallow depth of field, 50mm lens* | **Grok Imagine 2**, 1K. *A rainy neon-lit street in Tokyo at night, glowing shop signs reflected in wet asphalt, a lone person with a transparent umbrella, cinematic photograph, 35mm* |
| ![Постер, созданный нейросетью, с надписью ALPINE SUMMER](../../assets/image-generator/ai-image-generator-openai-image-2-5.webp) | ![Предметное фото оранжевого туристического фонаря, созданное нейросетью](../../assets/image-generator/ai-image-generator-imagegpt-v3.webp) |
| **OpenAI Image 2.5**, текст на картинке. *A vintage travel poster of a turquoise mountain lake with pine forest and snowy peaks, the headline ALPINE SUMMER in bold retro typography at the top, flat colors, screen print texture* | **ImageGPT v3**, предметная съёмка. *A product photo of a compact orange camping lantern isolated on a pale gray background, three-quarter view, clean studio lighting, soft shadow, e-commerce catalog style* |
| ![3D-рендер нейросети: красная панда-астронавт на космической станции](../../assets/image-generator/ai-image-generator-dream-weaver-v3.webp) | ![Цифровая живопись нейросети: каменный маяк на скале в шторм](../../assets/image-generator/ai-image-generator-photostab-v3-ultra.webp) |
| **Dream Weaver v3**, работает с ежедневным бонусом. *A cute red panda astronaut floating inside a space station, big curious eyes, soft 3D render, pastel colors, Pixar-style lighting* | **PhotoStab v3 Ultra**, работает с ежедневным бонусом. *An ancient stone lighthouse on a cliff during a storm, huge waves crashing, dramatic clouds lit by a beam of light, detailed digital painting, epic fantasy* |

**Midjourney 8.2** выдаёт четыре варианта за запуск:

![Четыре варианта портрета пожилого рыбака от Midjourney 8.2](../../assets/image-generator/ai-image-generator-midjourney-8-2-grid.webp)

*Portrait of an elderly fisherman with a weathered face and knitted cap, golden hour light on a
harbor, shallow depth of field, editorial photography, 85mm*

## Модели

| Модель | Для чего | Настройки и результат | Ежедневный бонус |
| --- | --- | --- | --- |
| Nano Banana 2 | Точное следование промпту, фотореализм, текст на картинке | 1K, 2K или 4K, 1 изображение | Только оплаченный баланс |
| Midjourney 8.2 | Фотореализм, концепт-арт, визуальные эффекты | Негативный промпт, 1K или 2K, 4 изображения | Только оплаченный баланс |
| OpenAI Image 2.5 | Следование промпту и детальные реалистичные сцены | 1K, качество Standard или High, до 2 изображений | Только оплаченный баланс |
| Grok Imagine 2 | Фотореалистичные изображения и текст на картинке | 1K или 2K, 1 изображение | Только оплаченный баланс |
| ImageGPT v3 | Фотореалистичная генерация по тексту | 1K или 2K, до 12 вариантов | Только оплаченный баланс |
| Velvet Render v5.1 | Фотографии и детальные реалистичные изображения | Негативный промпт, до 4 вариантов | Да |
| Studio Vision v3.6 | Детальные люди и фотореалистичные сцены | До 8 вариантов | Да |
| PhotoStab v3 Ultra | Детальные изображения и собственные обученные модели | До 3 вариантов | Да |
| Dream Weaver v3 | Реалистичные изображения и детальные 3D-сцены | 1 изображение | Да |

Каталог меняется: актуальные модели, настройки и цены всегда
[в форме генератора](https://problembo.com/ru/services/ai-image-generator?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-ru-image-generator-models).
Для части моделей перед первым запуском нужно подтвердить возраст.

## Как сгенерировать картинку

1. Войдите и опишите изображение: объект, обстановку, стиль, свет и композицию.
2. Выберите модель и соотношение сторон: 1:1, 3:4, 4:3, 9:16 или 16:9.
3. Укажите разрешение и число вариантов, если модель их поддерживает. Негативный промпт и
   референсы добавляйте, когда эти поля появляются в форме.
4. Проверьте цену, запустите генерацию и скачайте результат. Водяной знак не добавляется.

## Шаблон промпта

```text
[объект], [обстановка и действие], [тип или стиль], [свет и цвет], [камера и композиция]
```

Главное ставьте в начало и не противоречьте себе: не просите крупный план и общий план
одновременно. Для текста на картинке пишите точные слова в промпте и выбирайте модель, которая
хорошо справляется с типографикой: Nano Banana 2, OpenAI Image 2.5 или Grok Imagine 2.

## Ограничения

- Промпт: от 2 до 5000 символов.
- От 1 до 12 изображений за запуск, в зависимости от модели.
- Референсы: до 4 файлов JPG, PNG, WebP, AVIF, HEIC или HEIF до 15 МБ каждый, у моделей с их
  поддержкой.
- Результаты хранятся 3 дня или 30 дней, если оплаченный баланс не меньше $1.

## Бесплатно и без подписки

Подписки нет: у каждого запуска своя цена, она видна до старта. После входа бонусный баланс можно
восстанавливать до **$0.60 раз в сутки UTC** и тратить на модели с поддержкой бонуса. Коммерческое
использование разрешено для изображений, оплаченных с оплаченного баланса.

- [Открыть генератор изображений](https://problembo.com/ru/services/ai-image-generator?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-ru-image-generator-cta)
- [Цены и условия бонуса](https://problembo.com/ru/price?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-ru-image-generator-price)
- [Генерация изображений через API](api.md)
