# Документация HTTP API SmartAdmission

Актуальная версия интегрированного приложения (Flask) использует локальный адрес http://127.0.0.1:5000 при Python-запуске и http://127.0.0.1:8000 при Docker Compose. Общий контроллер — `projects/src/app.py`. Django REST Framework и OpenAPI не применяются. Автономные маршруты отдельных модулей не смешиваются с общим интерфейсом.

## Доступ и форматы

Сервер создаёт cookie-сессию после успешной POST-регистрации. Защищённые /api-маршруты используют ID из сессии и возвращают 401 без неё; веб-страницы перенаправляют гостя. HTML-формы отправляют form-urlencoded, а JSON-ответы содержат Content-Type application/json. У POST /api/match нет обязательного JSON-тела: параметры читаются исключительно из сохранённой анкеты. Результат нельзя запрашивать для произвольного user_id. Запросы с внешним Origin в POST блокируются (403); лимит тела — 64 КиБ.

| Метод и путь | Доступ | Вход | Успешный результат |
|---|---|---|---|
| GET / | Гость/сессия | — | HTML главной, 200 |
| GET /registration | Гость/сессия | — | HTML формы, 200 |
| POST /registration | Гость/сессия | form name,email,password,confirmation | 302, сессия и переход /profile |
| POST /logout | Гость/сессия | — | 302 на /, очистка сессии |
| GET /profile | Сессия | — | HTML формы, 200 |
| POST /profile | Сессия | поля анкеты | 302 на /matching |
| GET /matching | Сессия | — | HTML; без анкеты redirect /profile |
| POST /matching | Сессия | — | HTML выдачи, 200; без анкеты redirect |
| GET /api/health | Гость/сессия | — | JSON, 200 |
| GET /api/profile | Сессия | — | JSON profile или null, 200 |
| POST /api/match | Сессия | — | JSON результата, 200 |
| GET /api/match/last | Сессия | — | JSON result или null, 200 |

## Примеры ответов

GET /api/health

```json
{"modules":["matching","profile","registration"],"status":"ok"}
```

GET /api/profile (без сохранённой анкеты, сессия есть)

```json
{"profile": null}
```

GET /api/match/last (сессия есть, нет актуального результата)

```json
{"result": null}
```

POST /api/match — сокращённый пример структуры штатной пустой выдачи для валидной анкеты; дата иллюстративная.

```json
{
  "profile": {
    "schema_version": 1, "user_id": 1, "education_level": "master",
    "field": "business", "exam_score": 0.0, "budget_eur": 25000.0,
    "languages": [{"language": "en", "level": "C1"}],
    "preferred_countries": ["DE"], "climate": "any", "city_size": "any"
  },
  "recommendations": [],
  "catalog_type": "synthetic",
  "updated_at": "2026-12-28T00:00:00+00:00"
}
```

Полная запись рекомендации содержит поля catalog.payload, а также match, reasons, breakdown. Нормализованный профиль в выдаче не содержит личных полей citizenship, city, birth_date.

## Ошибки

| HTTP | Условие |
|---|---|
| 400 | Ошибка регистрации/валидации, некорректный запрос или параметры |
| 401 | Нет активной сессии для защищённого JSON API |
| 403 | POST из внешнего Origin |
| 404 | Неизвестный маршрут |
| 409 | Повторный email либо POST /api/match без анкеты |
| 413 | Превышен лимит тела запроса |
| 503 | Каталог или SQLite недоступны |
| 504 | Истекло время подбора |

Для 401 JSON имеет форму `{"message":"Сначала зарегистрируйся"}`. При отказе формы ошибки могут быть представлены HTML. Пустой список рекомендаций — HTTP 200. Если параметры анкеты изменены, старый сохранённый результат не выдаётся как актуальный. Полный набор термов и форматов: [data-model.md](data-model.md), [INTEGRATION.md](../projects/docs/INTEGRATION.md). Связь с моделями — [traceability.md](traceability.md).
