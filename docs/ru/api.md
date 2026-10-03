# API Problembo: один REST API для генерации изображений, видео и звука

[← К обзору](../../README.ru.md) · [English version](../en/api.md)

![API Problembo](../../assets/brand/problembo-api.webp)

[API Problembo](https://problembo.com/ru/api?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-ru-api-intro)
даёт программный доступ к тем же моделям, что и сайт: генерация изображений и аниме, редактирование
и улучшение фото, генерация видео, озвучка текста, музыка и другое. Один токен и один баланс на все
сервисы. Подписки нет: каждая задача оплачивается с оплаченного баланса.

## Сервисы

Каждый сервис принимает `POST /apis/v1/client/{contractId}/tasks` и возвращает `taskId`.

| Сервис | `contractId` |
| --- | --- |
| Генератор изображений, генератор аниме | `image-gen` |
| ИИ-фоторедактор, расширение изображений | `image-edit` |
| Генератор видео | `video-gen` |
| Улучшение качества фото | `image-upscale` |
| Улучшение видео, повышение FPS, стабилизация | `video-enhance` |
| Замена лица | `face-swap` |
| Удаление фона | `background-removal` |
| Удаление объектов | `object-removal` |
| Виртуальная примерочная | `virtual-try-on` |
| Озвучка текста, клонирование голоса | `tts` |
| Генерация музыки | `music-generation` |
| Обучение модели изображений (LoRA) | `train-image` |

Схема запроса каждого сервиса публична и не требует токена:
`GET https://problembo.com/apis/v1/client/api-contracts/{contractId}`. Готовое тело запроса проще
всего получить кнопкой **Json for API** в форме сервиса на сайте.

## Быстрый старт

1. Войдите и создайте токен на
   [странице API-токенов](https://problembo.com/ru/account/tokens?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-ru-api-tokens).
2. Пополните баланс: API-задачи оплачиваются с оплаченного баланса.
3. Отправьте задачу, опрашивайте `GET /apis/v1/client/operations/{taskId}` до завершения и скачайте
   результат.

### curl

```bash
export PROBLEMBO_API_TOKEN="pbo_pat_..."

# 1. Отправить задачу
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

# 2. Опрашивать, пока status не станет SUCCEEDED, FAILED, TIMED_OUT или CANCELLED
curl https://problembo.com/apis/v1/client/operations/fd79a005-... \
  -H "Authorization: Bearer $PROBLEMBO_API_TOKEN"
```

Завершённая операция содержит временные ссылки на файлы:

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

### Другие примеры запросов

Увеличить фото в 4 раза по публичной ссылке (`image-upscale`):

```json
{
  "modelId": "hyper-upscale-v5-realism",
  "sourceImageFileIds": ["https://example.com/photo.jpg"],
  "upscaleFactor": 4
}
```

Отредактировать фото по тексту (`image-edit`):

```json
{
  "modelId": "nano-banana-2-edit",
  "prompt": "Замени фон на морское побережье на закате. Человека не меняй.",
  "sourceImageFileIds": ["https://example.com/portrait.jpg"],
  "resolution": "1K"
}
```

Видео из текста (`video-gen`):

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

Локальные файлы загружаются через presigned-ссылки, см.
[руководство по загрузке файлов](https://problembo.com/ru/docs/dev/upload-files?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-ru-api-upload).
Необязательный `idempotencyKey` защищает от повторной отправки.

## Зачем это нужно

- Один API для моделей изображений, видео, звука и редактирования вместо нескольких аккаунтов у
  разных провайдеров.
- Один токен и один баланс, оплата за задачу, без подписки.
- Те же модели и цены, что в браузере: запрос можно сначала проверить на сайте, а потом
  автоматизировать.
- Публичные контракты и примеры запросов, которые генерируют формы сайта.

## Ссылки

- [Обзор API](https://problembo.com/ru/api?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-ru-api-cta)
- [Документация для разработчиков](https://problembo.com/ru/docs/dev?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-ru-api-docs)
- [Цены](https://problembo.com/ru/price?utm_source=github&utm_medium=referral&utm_campaign=free-ai-image-video-tools&utm_content=docs-ru-api-price)

Не коммитьте API-токены в Git: храните их в переменных окружения или менеджере секретов.
