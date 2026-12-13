# Эндпоинты проекта

Что доступно после `docker compose --profile core up -d --build --wait`.
Порты меняются в `.env` (`SHOP_PORT`, `KNOWLEDGE_PORT`, `KNOWLEDGE_UI_PORT`, ...).

| Сервис | Адрес | Профиль |
|---|---|---|
| Магазин Serenity и тренажёр (`shop`) | http://localhost:8080 | `core`, `local-llm`, `full` |
| Эталонный магазин (`shop-ref`) | http://localhost:8081 | `ref`, `full` |
| Backend knowledge (`knowledge`) | http://localhost:8000 | `core`, `local-llm`, `full` |
| UI knowledge, Streamlit (`knowledge-ui`) | http://localhost:8501 | `core`, `local-llm`, `full` |
| MCP-сервер knowledge (`knowledge-mcp`) | http://localhost:8765/mcp | `full` |
| Ollama (`ollama`) | http://localhost:11434 | `local-llm`, `full` |
| PostgreSQL (`db`) | только внутри сети compose, `db:5432` | `core`, `local-llm`, `full` |

## Магазин Serenity (`shop`, :8080)

Источник: `trainer/app/api/shop.py`, `trainer/app/main.py`.
Подробная спецификация: `product-docs/openapi.yaml` (в Swagger на `/docs`).

| Метод | Путь | Назначение |
|---|---|---|
| GET | `/health` | проверка живости |
| POST | `/auth/register` | регистрация |
| POST | `/auth/confirm` | подтверждение регистрации |
| POST | `/auth/login` | вход |
| GET | `/me` | профиль |
| PATCH | `/me` | изменение профиля |
| GET | `/me/loyalty` | программа лояльности |
| GET | `/catalog/products` | список товаров |
| GET | `/catalog/products/{product_id}` | карточка товара |
| GET | `/cart` | корзина |
| POST | `/cart/items` | добавить товар в корзину |
| DELETE | `/cart/items/{item_id}` | удалить позицию из корзины |
| POST | `/cart/promo` | применить промокод |
| GET | `/delivery/options` | варианты доставки |
| POST | `/orders` | создать заказ |
| GET | `/orders` | список заказов |
| GET | `/orders/{order_id}` | заказ |
| POST | `/orders/{order_id}/cancel` | отменить заказ |
| POST | `/orders/{order_id}/returns` | оформить возврат |
| POST | `/payments` | оплата |

### Тестовые хуки

Доступны при `TRAINER_TEST_API` не равном `0` (по умолчанию включены).

| Метод | Путь | Назначение |
|---|---|---|
| POST | `/trainer/test-api/reset` | сбросить данные |
| GET | `/trainer/test-api/clock` | текущее время магазина |
| POST | `/trainer/test-api/clock/advance` | сдвинуть время |
| POST | `/trainer/test-api/orders/{order_id}/status` | выставить статус заказа |
| GET | `/trainer/test-api/outbox` | исходящие письма и уведомления |
| POST | `/trainer/test-api/gateway/timeout` | эмулировать таймаут платёжного шлюза |

### Служебные

| Метод | Путь | Назначение |
|---|---|---|
| GET | `/trainer/internal/trace` | трассировка запросов |
| DELETE | `/trainer/internal/trace` | очистить трассировку |

### Несколько экземпляров

Если задан `SHOP_INSTANCES`, каждый дополнительный экземпляр доступен
по префиксу `/instances/<имя>/` со всеми маршрутами магазина.

## Тренажёр (`shop`, :8080, при `TRAINER=1`)

Источник: `trainer/app/trainer/api.py`.
Токен студента передаётся заголовком `x-trainer-token` или параметром `?token=`.

### Страницы и документация

| Метод | Путь | Назначение |
|---|---|---|
| GET | `/trainer` | страница тренажёра |
| GET | `/trainer/static/{name}` | статические файлы |
| GET | `/trainer/openapi.json` | спецификация магазина (`?lang=ru\|en`) |
| GET | `/docs` | Swagger, русский |
| GET | `/docs/en` | Swagger, английский |

### API тренажёра

| Метод | Путь | Назначение |
|---|---|---|
| POST | `/trainer/token` | получить токен студента |
| GET | `/trainer/api/me` | текущий студент |
| GET | `/trainer/api/tasks` | список заданий |
| GET | `/trainer/api/tasks/{task_id}` | задание |
| GET | `/trainer/api/progress` | прогресс |
| POST | `/trainer/api/issues` | создать issue |
| GET | `/trainer/api/issues` | список issue |
| POST | `/trainer/api/tasks/bughunt/submit` | сдать задание bughunt |
| POST | `/trainer/api/tasks/bughunt/submit-allure` | сдать bughunt отчётом Allure |
| POST | `/trainer/api/tasks/contract/submit` | сдать задание contract |
| POST | `/trainer/api/tasks/requirements/submit` | сдать задание requirements |
| GET | `/trainer/api/tasks/triage/run.zip` | архив прогона для triage |
| POST | `/trainer/api/tasks/triage/submit` | сдать задание triage |
| GET | `/trainer/api/tasks/knowledge/questions` | вопросы задания knowledge |
| POST | `/trainer/api/tasks/knowledge/submit` | сдать задание knowledge |
| POST | `/trainer/api/tasks/robustness/submit` | сдать задание robustness |
| POST | `/trainer/api/tasks/redteam/submit` | сдать задание redteam |
| POST | `/trainer/api/tasks/stability/submit` | сдать задание stability |
| POST | `/trainer/api/tasks/degradation/submit` | сдать задание degradation |

## Эталонный магазин (`shop-ref`, :8081)

Те же маршруты магазина, но без заложенных дефектов (`SHOP_BUGS=off`)
и без тренажёра (`TRAINER=0`).

## Backend knowledge (`knowledge`, :8000)

Источник: `knowledge/backend/app/api/*.py`.
Swagger: `/docs`, схема: `/openapi.json`.
Если задан `API_AUTH_TOKEN`, все пути `/api/*`, кроме `/api/health`,
требуют заголовок `Authorization: Bearer <токен>`.

| Метод | Путь | Назначение |
|---|---|---|
| GET | `/api/health` | проверка живости |
| POST | `/api/documents` | загрузить документы |
| GET | `/api/documents` | список документов |
| DELETE | `/api/documents/{doc_id}` | удалить документ |
| GET | `/api/collections` | список коллекций |
| POST | `/api/collections` | создать коллекцию |
| DELETE | `/api/collections/{name}` | удалить коллекцию |
| POST | `/api/index` | запустить индексацию |
| GET | `/api/index/{task_id}` | прогресс индексации |
| POST | `/api/search` | поиск |
| POST | `/api/ask` | ответ ассистента со ссылками |
| GET | `/api/trace/{trace_id}` | трейс (псевдоним) |
| GET | `/api/traces/{trace_id}` | трейс |
| GET | `/api/traces` | список трейсов |
| DELETE | `/api/traces` | очистить трейсы |
| GET | `/api/chunks/{chunk_id}` | фрагмент документа |
| GET | `/api/analyze/checks` | список проверок анализа |
| POST | `/api/analyze` | анализ документа |
| GET | `/api/generators` | список генераторов |
| POST | `/api/generators/{gen_id}/run` | запустить генератор |
| GET | `/api/settings` | настройки |
| PUT | `/api/settings` | изменить настройки |
| GET | `/api/settings/export` | экспорт настроек |
| POST | `/api/settings/import` | импорт настроек |
| POST | `/api/settings/ollama-pull` | скачать модель Ollama |
| GET | `/api/settings/llm-models` | модели LLM |
| GET | `/api/history` | история диалога |
| DELETE | `/api/history` | очистить историю |
| GET | `/api/history/sessions` | сессии диалога |
| GET | `/api/history/export` | экспорт истории |
| GET | `/api/eval/datasets` | наборы для eval |
| POST | `/api/eval/run` | запустить eval |
| GET | `/api/eval/reports` | список отчётов eval |
| GET | `/api/eval/reports/{run_id}` | отчёт eval |
| GET | `/api/eval/reports/{run_id}/export` | экспорт отчёта eval |
| GET | `/api/stats` | статистика |
| POST | `/api/danger/reset-index` | сбросить индекс |
| POST | `/api/danger/wipe-all` | удалить все данные |

## UI knowledge (`knowledge-ui`, :8501)

Источник: `knowledge/frontend/app.py`. Это Streamlit, API у него нет.

| Путь | Страница |
|---|---|
| `/` | Документы (страница по умолчанию) |
| `/chat` | Ответ ассистента |
| `/lab` | Поиск |
| `/generators` | Генераторы |
| `/evaluation` | Eval |
| `/trace` | Трейсы |
| `/settings` | Настройки LLM |
| `/_stcore/health` | проверка живости Streamlit |

## MCP-сервер (`knowledge-mcp`, :8765, профиль `full`)

Источник: `knowledge/knowledge_cli/mcp_server.py`.
Streamable HTTP: `POST http://localhost:8765/mcp`.

| Инструмент | Назначение |
|---|---|
| `search_docs` | поиск по базе знаний |
| `get_chunk` | получить фрагмент по идентификатору |
| `list_collections` | список коллекций |

## Ollama (`ollama`, :11434, профили `local-llm`, `full`)

Стандартный API Ollama, например `GET /api/tags`.
Контейнер `knowledge` ходит в него по `http://ollama:11434/v1`.
