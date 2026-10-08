# Бесплатный генератор аниме нейросетью: персонажи, манга и иллюстрации

[← К обзору](../../README.ru.md) · [English version](../en/anime-generator.md)

[Генератор аниме Problembo](https://problembo.com/ru/services/anime-generator?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-ru-anime-intro)
превращает текстовое описание в аниме-арт, мангу, персонажей и сцены. Сравнивайте несколько
аниме-моделей, выбирайте кадр и смотрите точную цену до запуска. Пять из шести моделей работают с
бесплатным ежедневным бонусом.

## Примеры

| | | |
| --- | --- | --- |
| ![Аниме-арт: беловолосая рыцарша в доспехах на стене замка на закате](../../assets/anime-generator/anime-generator-knight.webp) | ![Аниме-арт: лис-путешественник с картой на лесной тропе](../../assets/anime-generator/anime-generator-fox.webp) | ![Аниме-арт: персонаж в красном шарфе на дождливой неоновой улице](../../assets/anime-generator/anime-generator-neon.webp) |
| Рыцарша на стене замка — WaifuStudio v2.6 | Лис-путешественник — WaifuStudio v2.6 | Неоновая улица — Anime XL v9 |
| ![Аниме-арт: ведьма летит на метле над приморским городом](../../assets/anime-generator/anime-generator-witch.webp) | ![Аниме-арт: девушка в красном кимоно под цветущей сакурой](../../assets/anime-generator/anime-generator-sakura.webp) | ![Чёрно-белая манга: самурай в бамбуковом лесу](../../assets/anime-generator/anime-generator-samurai.webp) |
| Ведьма над городом — Animake v1.1 | Кимоно под сакурой — Velvet Render v5 | Манга-самурай — Manga Master v4 |

## Модели

| Модель | Для чего | Настройки и результат | Ежедневный бонус |
| --- | --- | --- | --- |
| WaifuStudio v2.6 | Детальные аниме-персонажи и стилизованные сцены | Стили, референс, негативный промпт, до 12 вариантов | Да |
| Anime XL v9 | Детальные персонажи и выразительный аниме-арт | Референс, негативный промпт, до 12 вариантов | Да |
| Animake v1.1 | Быстрые наброски персонажей, иллюстраций и сцен | Стили, до 8 вариантов | Да |
| Velvet Render v5.1 Anime | Детальные иллюстрации в аниме-стиле | Негативный промпт, до 4 вариантов | Да |
| Rev Animated v2.7 | Аниме, стилизация и более реалистичные иллюстрации | Референс, негативный промпт, до 12 вариантов | Да |
| Manga Master v4 | Манга, аниме-арт и фурри | Негативный промпт, до 4 вариантов | Только оплаченный баланс |

Для части моделей перед первым запуском нужно подтвердить возраст. Актуальный каталог —
[в форме генератора](https://problembo.com/ru/services/anime-generator?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-ru-anime-models).

## Структура промпта

```text
[число персонажей], [внешность], [одежда], [поза или действие],
[окружение], [свет и палитра], [камера и композиция]
```

Аниме-модели лучше понимают английские теги. Пример:

```text
1girl, solo, short silver hair, green eyes, dark blue coat, holding a paper lantern,
snowy city, evening, soft warm light, full body. She is walking toward the viewer as snow falls.
```

Кадр манги:

```text
1woman, black hair, long coat, running through a rainy city at night,
full body, low camera angle, dramatic lighting, monochrome manga panel
```

Для негативного промпта обычно хватает `text, watermark, logo, extra fingers, bad hands`.

## Аниме из фото и узнаваемый персонаж

WaifuStudio v2.6, Anime XL v9 и Rev Animated v2.7 принимают референс. Загрузите фото или лист
персонажа и напишите, что из него взять: лицо, одежду, позу или палитру. Получится новое
изображение, а не точная копия. Для серии повторяйте в каждом промпте одинаковые волосы, глаза,
одежду и цвета.

## Ограничения

- Промпт: от 2 до 5000 символов; от 1 до 12 вариантов за запуск в зависимости от модели.
- Соотношения сторон: 1:1, 3:4, 4:3, 9:16 и 16:9.
- Референсы: до 4 файлов JPG, PNG, WebP, AVIF, HEIC или HEIF до 15 МБ каждый.

## Бесплатно и без подписки

Подписки и водяного знака нет. Цена каждого запуска видна до старта. Бонусный баланс можно
восстанавливать до **$0.60 раз в сутки UTC**, он работает со всеми моделями выше, кроме
Manga Master v4.

- [Открыть генератор аниме](https://problembo.com/ru/services/anime-generator?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-ru-anime-cta)
- [Цены и условия бонуса](https://problembo.com/ru/price?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-ru-anime-price)
- [Генерация аниме через API](api.md) (контракт `image-gen`)
