# Логическая модель и словарь данных

## ER-01 — модель хранения в SQLite

![ER-01](diagrams/er-diagram.svg)

Диаграмма отражает фактические таблицы SQLite и логические связи, поддерживаемые приложением; Django-модели отсутствуют. Учётная запись выделяется как идентификатор пользователя, анкета хранит его изменяемые параметры, программа описывает единицу каталога, результат хранит последний подбор. Для каждого аккаунта существует ноль или одна анкета и ноль или один последний результат; после успешного создания профиля/расчёта запись обновляется по ID. Каталог связан с результатом через вложенные копии рекомендованных программ, поэтому логическое отношение многие-ко-многим не представлено самостоятельной таблицей и не является внешним ключом. Поле settings.key с меткой seeded используется при первичном наполнении и не является предметной сущностью. Пунктиром показаны логические ссылки или связи JSON, а не SQL FOREIGN KEY. Такая модель обеспечивает ключевой процесс чтения профиля, отбора и выдачи результатов; API отдаёт структурированный JSON, преобразованный из таблиц. Отдельные сущности «Страна», «Язык», «Университет» представлены значениями и атрибутами каталога/анкеты, а не самостоятельными реляционными таблицами.

Требование о не менее четырёх самостоятельных предметных сущностях сверх учётной записи в физической модели не выполнено: фактически имеются три основных предметных таблицы (profile, catalog, matches) и одна служебная settings. Моделирование дополнительных объектов как отдельных сущностей и нормализация связей относятся к перспективе. Это явно отмечено для согласованности ER, DDL и API.

## Сущности, идентификаторы, связи, ограничения, реализация

| Сущность | Назначение | Идентификатор | Связи | Ограничения и реализация |
|---|---|---|---|---|
| Учётная запись | Идентификация владельца, регистрация | users.id INTEGER PRIMARY KEY AUTOINCREMENT | 1:0..1 с анкетой, 1:0..1 с результатом | email UNIQUE и NOT NULL; хеш и соль, обязательные имя и email; `modules/user-registration/service.py` |
| Анкета | Образовательные и личные параметры владельца | profile.id INTEGER PRIMARY KEY; соответствует users.id логически | Каждый профиль предназначен одному существующему пользователю; 0..1 результат по владельцу | data TEXT NOT NULL; запись заменяется; валидация на сервере; `modules/applicant-profile/app.py` |
| Программа каталога | Условия обучения/допуска | catalog.id INTEGER PRIMARY KEY, берётся из JSON | 0..* результатов могут содержать копии 0..* программ | payload TEXT NOT NULL; локальные 60 записей; `modules/university-matching/catalog.json`, service.py |
| Результат подбора | Последний снимок подбора | matches.user_id INTEGER PRIMARY KEY | 1 владелец, параметры его анкеты, вложенные копии программ | fingerprint, result, updated_at TEXT NOT NULL; upsert; `modules/university-matching/service.py` |
| Настройка (служебная) | Отметка первичного наполнения | settings.key TEXT PRIMARY KEY | Связь с каталогом процедурная | seeded предотвращает повторную загрузку; `modules/university-matching/service.py` |

SQL-внешние ключи не объявлены. user_id берётся из Flask session. Логические кратности описывают состояние, создаваемое приложением, но не самостоятельные гарантии уровня SQL. Встроенные списки languages, preferred_countries, recommendations и entry_levels — JSON-массивы, не ассоциативные таблицы.

## Словарь данных

Типы JSON ниже являются логическими типами внутри SQLite TEXT. «Да» означает обязательность в физическом столбце или нормализованной структуре, если не указано иначе. Примеры синтетические. Параметры анкеты обязательны после успешной валидации; массив стран может быть пустым.

| Сущность | Атрибут | Тип | Обяз. | Пример | Назначение |
|---|---|---|---|---|---|
| users | id | integer PK | Да | 1 | ID аккаунта |
| users | name | text | Да | Тестовый абитуриент | Имя |
| users | email | text unique | Да | demo-01@example.test | Нормализованный email |
| users | password_hash | text | Да | условный хеш | Хеш PBKDF2, не пароль |
| users | salt | text | Да | условная соль | Случайная соль |
| users | email_confirmed | integer | Да | 1 | Демонстрационное подтверждение |
| profile | id | integer PK | Да | 1 | ID владельца (логическая ссылка) |
| profile | data | text JSON | Да | {...} | Каноническая анкета |
| profile.data | schema_version | integer | Да | 1 | Версия формата |
| profile.data | user_id | integer | Да | 1 | Владелец |
| profile.data | citizenship | string | Да | Россия | Гражданство |
| profile.data | city | string | Да | Москва | Город |
| profile.data | birth_date | ISO date | Да | 2000-05-15 | Дата рождения |
| profile.data | education_level | enum | Да | master | Уровень |
| profile.data | field | enum | Да | business | Направление |
| profile.data | exam_score | number | Да | 95 | Балл 0–100 |
| profile.data | budget_eur | number | Да | 25000 | Годовой бюджет 1–1000000 |
| profile.data | languages | array objects | Да | [{"language":"en","level":"C1"}] | Языки и уровни |
| profile.data | preferred_countries | array strings | Да | ["DE","NL"] | Страны или пустой массив |
| profile.data | climate | enum | Да | any | Климат |
| profile.data | city_size | enum | Да | large | Размер города |
| catalog | id | integer PK | Да | 1 | ID программы |
| catalog | payload | text JSON | Да | {...} | Сведения программы |
| catalog.payload | id | integer | Да | 1 | Совпадает с ID строки |
| catalog.payload | name | string | Да | Учебный университет «Рейн» | Название учреждения |
| catalog.payload | program | string | Да | ИТ и аналитика | Название программы |
| catalog.payload | country | enum | Да | DE | Код страны |
| catalog.payload | climate | enum | Да | mild | Климат |
| catalog.payload | city_size | enum | Да | large | Размер города |
| catalog.payload | field | enum | Да | it | Направление |
| catalog.payload | entry_levels | array strings | Да | ["secondary"] | Допустимый уровень образования |
| catalog.payload | annual_cost_eur | number | Да | 9200 | Годовая стоимость |
| catalog.payload | min_score | number | Да | 55 | Минимальный балл |
| catalog.payload | language | enum | Да | en | Язык обучения |
| catalog.payload | min_language_level | enum | Да | B2 | Минимальный уровень |
| matches | user_id | integer PK | Да | 1 | Владелец результата |
| matches | fingerprint | text | Да | условный SHA-256 | Отпечаток нормализованной анкеты |
| matches | result | text JSON | Да | {...} | Снимок и выдача |
| matches | updated_at | ISO datetime text | Да | 2026-12-28T00:00:00+00:00 | Время расчёта |
| matches.result | profile | object | Да | {"user_id":1,...} | Снимок параметров подбора |
| matches.result | recommendations | array objects | Да | [] | Копии программ и рейтинг, причины, breakdown |
| matches.result | catalog_type | string | Да | synthetic | Тип каталога |
| matches.result | updated_at | ISO datetime | Да | 2026-12-28T00:00:00+00:00 | Время выдачи |
| recommendation | match | integer | Да | 85 | Округлённый показатель |
| recommendation | reasons | array strings | Да | ["Бюджет достаточен"] | Пояснения |
| recommendation | breakdown | object numbers | Да | {"academic":30.0,...} | Компоненты рейтинга |
| settings | key | text PK | Да* | seeded | Служебная метка; значение приложения |

* SQLite объявляет settings.key как PRIMARY KEY без отдельного NOT NULL; приложение записывает строку seeded.

## Согласование с потоками и интерфейсом

D1 users — P1 регистрации; D2 profile — P2 обработки анкеты и P3 чтения параметров; D3 catalog — P3 фильтрации; D4 matches — P3 записи и выдачи. /api/profile возвращает структурированную анкету или null. /api/match возвращает новый результат, /api/match/last — актуальный сохранённый результат или null. Список recommendations содержит копии сведений каталога, а не реляционную связь через таблицу M:N. Веб-интерфейс Jinja2 отображает формы и карточки без React. Таблица settings используется при инициализации каталога и не передаётся через API.

[Исходник ER](diagrams/er-diagram.dot), [DFD](dfd.md), [API](api.md), [матрица](traceability.md).
