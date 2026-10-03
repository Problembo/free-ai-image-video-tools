<p align="center">
  <a href="https://problembo.com/ru?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-ru-logo">
    <img src="assets/brand/problembo-logo.png" alt="Логотип Problembo" width="250">
  </a>
</p>

<h1 align="center">Бесплатная нейросеть для картинок, аниме и видео — Problembo</h1>

<p align="center">
  <a href="README.md">English</a> · <b>Русский</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/%D0%B1%D0%BE%D0%BD%D1%83%D1%81-%D0%B4%D0%BE%20%240.60%20%D0%B2%20%D0%B4%D0%B5%D0%BD%D1%8C-f59e0b" alt="Бонус до $0.60 в день">
  <img src="https://img.shields.io/badge/%D0%BF%D0%BE%D0%B4%D0%BF%D0%B8%D1%81%D0%BA%D0%B0-%D0%BD%D0%B5%20%D0%BD%D1%83%D0%B6%D0%BD%D0%B0-2563eb" alt="Подписка не нужна">
  <img src="https://img.shields.io/badge/%D0%B2%D0%BE%D0%B4%D1%8F%D0%BD%D0%BE%D0%B9%20%D0%B7%D0%BD%D0%B0%D0%BA-%D0%BD%D0%B5%D1%82-2563eb" alt="Без водяного знака">
  <img src="https://img.shields.io/badge/REST%20API-%D0%B5%D1%81%D1%82%D1%8C-16a34a" alt="Есть REST API">
</p>

[Problembo](https://problembo.com/ru?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-ru-intro)
— онлайн-мастерская ИИ-инструментов: генератор изображений, генератор аниме, генератор видео,
ИИ-фоторедактор, улучшение качества фото и конвертер файлов. Один аккаунт, один баланс, всё
работает в браузере. Те же сервисы доступны через REST API.

**Каждый пользователь после входа может раз в сутки восстановить бесплатный бонусный баланс до
$0.60** и тратить его на модели с отметкой о поддержке бонуса. Это примерно десяток правок фото или
несколько генераций картинок в день без оплаты. Сверх бонуса вы платите за каждый запуск, видите
точную цену до старта и не покупаете подписку.

![Изображения, созданные в Problembo: Nano Banana 2, Grok Imagine 2, OpenAI Image 2.5, Midjourney 8.2, Dream Weaver v3, PhotoStab v3 Ultra и ImageGPT v3](assets/problembo-ai-image-generator-showcase.webp)

<sub>Все изображения в репозитории созданы или отредактированы в Problembo. Промпты и модели указаны
на страницах сервисов.</sub>

## Сервисы

| Сервис | Что делает | Ежедневный бонус | Подробнее | Открыть |
| --- | --- | --- | --- | --- |
| Генератор изображений | Фото, иллюстрации, постеры и предметная съёмка по текстовому описанию; 1K–4K у отдельных моделей | Отдельные модели | [описание](docs/ru/ai-image-generator.md) | [Попробовать](https://problembo.com/ru/services/ai-image-generator?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-ru-table-image-generator) |
| Генератор аниме | Аниме-персонажи, манга и иллюстрации, стили и референсы | Большинство моделей | [описание](docs/ru/anime-generator.md) | [Попробовать](https://problembo.com/ru/services/anime-generator?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-ru-table-anime-generator) |
| Генератор видео | Видео из текста и из фото, первый и последний кадр, звук у отдельных моделей | — | [описание](docs/ru/ai-video-generator.md) | [Попробовать](https://problembo.com/ru/services/ai-video-generator?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-ru-table-video-generator) |
| ИИ-фоторедактор | Опишите правку словами: заменить фон, убрать человека, сменить одежду или время года | Отдельные модели | [описание](docs/ru/ai-photo-editor.md) | [Попробовать](https://problembo.com/ru/services/ai-photo-editor?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-ru-table-photo-editor) |
| Улучшение качества фото | Увеличение до 6 раз, меньше шума, размытия и JPEG-артефактов | Отдельные модели | [описание](docs/ru/image-upscale.md) | [Попробовать](https://problembo.com/ru/services/image-ai-upscale?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-ru-table-upscale) |
| Конвертер файлов | HEIC/WebP в JPG, MOV в MP4, видео в MP3, фото в PDF, аудио и видео в текст | Все операции | [описание](docs/ru/file-converter.md) | [Попробовать](https://problembo.com/ru/services/file-converter?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-ru-table-file-converter) |
| REST API | Один токен и один баланс для генерации и обработки изображений, видео и звука | Оплаченный баланс | [описание](docs/ru/api.md) | [API](https://problembo.com/ru/api?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-ru-table-api) |

В каталоге есть и другие инструменты: озвучка текста, генерация музыки, замена лица, удаление фона
и объектов, виртуальная примерочная, улучшение видео и обучение LoRA:
[все сервисы](https://problembo.com/ru/services?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-ru-all-services).

## Примеры

### Видео из текста и из фото

| Видео из текста | Видео из фото |
| --- | --- |
| ![Видео из текста нейросетью: бумажный кораблик плывёт по дождливой улице](assets/video-generator/ai-video-generator-text-to-video-paper-boat.webp) | ![Оживление картинки нейросетью: красная панда-астронавт машет рукой](assets/video-generator/ai-video-generator-image-to-video-red-panda.webp) |
| Grok Imagine Video 1.5, 6 с, 720p. [MP4 со звуком](assets/video-generator/ai-video-generator-text-to-video-paper-boat.mp4) | Grok Imagine Video 1.5 оживляет картинку из Dream Weaver v3. [MP4 со звуком](assets/video-generator/ai-video-generator-image-to-video-red-panda.mp4) |

### ИИ-фоторедактор: одна фраза вместо фотошопа

![ИИ-фоторедактор до и после: офисный фон заменён на пляж на закате](assets/photo-editor/ai-photo-editor-replace-background.webp)

> «Замени фон на морское побережье на закате. Девушку, её позу, лицо и одежду не меняй.» —
> Nano Banana 2

![ИИ-фоторедактор до и после: оранжевый фонарь перенесён с белого фона в ночной лагерь](assets/photo-editor/ai-photo-editor-product-scene.webp)

> «Поставь этот фонарь на мшистый камень в ночном лесном лагере, фонарь включён и светит тёплым
> светом.» — Nano Banana 2

Больше примеров: [страница фоторедактора](docs/ru/ai-photo-editor.md).

### Генератор аниме

![Аниме-арты, созданные в WaifuStudio v2.6, Anime XL v9, Animake v1.1, Velvet Render v5 и Manga Master v4](assets/problembo-ai-anime-generator-showcase.webp)

### Улучшение качества фото: 320 px → 1280 px

![Улучшение качества фото до и после: машина 320 px увеличена в 4 раза моделью Hyper Upscale v5 Realism](assets/image-upscale/image-upscale-hyper-upscale-v5-realism.webp)

## Как работает бесплатный ежедневный бонус

- Войдите через почту, Google или VK. Карта не нужна.
- Раз в сутки по UTC восстановите бонусный баланс до **$0.60** на
  [странице бонуса](https://problembo.com/ru/account/bonus?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-ru-bonus).
  Тем, кто пополнял баланс в последние 35 дней, бонус начисляется автоматически.
- Бонус тратится на модели с отметкой о поддержке бонуса. Например, $0.60 хватает примерно на
  12–15 правок в фоторедакторе моделями ImageGPT v2 и v3.5. Все операции конвертера файлов тоже
  можно оплатить бонусом.
- Это не безлимит: если модель требует оплаченных средств, форма покажет это до запуска.

## Платите за результат, а не за подписку

- У каждого запуска своя цена, она видна до нажатия кнопки.
- Один баланс для всех инструментов: в браузере и через API.
- Водяной знак не добавляется, сторонней рекламы в интерфейсе нет.
- Коммерческое использование разрешено для результатов, оплаченных с оплаченного баланса, с учётом
  прав третьих лиц и условий моделей.

Актуальные цены:
[страница тарифов](https://problembo.com/ru/price?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-ru-price).

## Доступ по API

Основные медиа-сервисы доступны через один REST API: отправляете задачу, опрашиваете статус и
скачиваете результат.

```bash
curl -X POST https://problembo.com/apis/v1/client/image-gen/tasks \
  -H "Authorization: Bearer $PROBLEMBO_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"modelId": "nano-banana-2-generate", "prompt": "A ceramic coffee cup on a walnut table, soft window light", "imageCount": 1, "resolution": "1K"}'
```

Пример на Python, список сервисов и опрос статуса: [руководство по API](docs/ru/api.md).
Официальная документация:
[problembo.com/ru/docs/dev](https://problembo.com/ru/docs/dev?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-ru-api-docs).

Часть моделей доступна только взрослым после подтверждения возраста в профиле.

## Ссылки

- Сайт: [problembo.com](https://problembo.com/ru?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-ru-footer)
- API: [problembo.com/ru/api](https://problembo.com/ru/api?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-ru-footer-api)
- Цены и условия бонуса: [problembo.com/ru/price](https://problembo.com/ru/price?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=readme-ru-footer-price)
