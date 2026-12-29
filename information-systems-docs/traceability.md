# Матрица трассируемости

Статус «реализовано» означает наличие соответствующего кода в архиве технического main 6b3500b, а не утверждение о выполненных дополнительно проверках. Статус «перспектива» означает отсутствие функции в нынешнем продукте.

## IDEF0 и функциональные требования

| Артефакт | Где описан | Где реализован | Статус / проверка |
|---|---|---|---|
| A0, FR-01–10 | [IDEF0](idef0.md), [описание](project-description.md) | projects/src/app.py, modules/ | Реализовано; tests/automated/test_integration.py |
| A1, FR-01/02/09 | A0 | install_registration, requires_user; modules/user-registration/service.py; /registration, /logout | Реализовано; test_registration.py |
| A2, FR-03/04/09 | A0 | install_profile; modules/applicant-profile/app.py; /profile, /api/profile | Реализовано; test_profile.py |
| A3, FR-05–09 | A0 | install_matching; modules/university-matching/service.py; /matching, /api/match, /api/match/last | Реализовано; test_matching.py, test_integration.py |
| A31 | A3 | profile_for_user, validate_profile, requires_user | Реализовано |
| A32 | A3 | load_catalog, rank_universities | Реализовано |
| A33 | A3 | match_and_save, get_last, valid_history | Реализовано |
| FR-10 | Описание | service.init_db, catalog.json, /api/health | Реализовано; smoke |
| FR-P01 | Описание | Повторный login | Перспектива |
| FR-P02/03 | Описание | Администрирование, вторая роль, удаление | Перспектива |
| FR-P04 | Описание | Сравнение/избранное/экспорт/внешние данные | Перспектива |
| FR-P05 | Описание | Полностью нормализованная модель | Перспектива |

## ER и данные

| Артефакт | Где описан | Где реализован | Статус |
|---|---|---|---|
| Учётная запись, PK и уникальный email | [ER-01](data-model.md) | modules/user-registration/service.py → users | Реализовано |
| Анкета | ER-01 | modules/applicant-profile/app.py → profile | Реализовано |
| Программа | ER-01 | modules/university-matching/service.py → catalog; catalog.json | Реализовано |
| Результат | ER-01 | modules/university-matching/service.py → matches | Реализовано |
| Служебная настройка | ER-01 | modules/university-matching/service.py → settings | Реализовано (не предметная сущность) |
| Связь users–profile, users–matches | ER-01 | ID сессии, profile.id и matches.user_id | Логическая, SQL FK нет |
| Связь profile–matches | ER-01 | Снимок профиля в matches.result, valid_history | Логическая |
| Связь catalog–matches | ER-01 | JSON recommendations содержит копии записей | Логическая, отдельной M:N таблицы нет |
| Страна, язык, университет | ER-01 | Атрибуты и кодовые справочники | Отдельные сущности — перспектива |

## DFD

| Артефакт | Поток / хранилище | Где реализован |
|---|---|---|
| F1 | Данные регистрации / выхода | POST /registration, POST /logout |
| F2 | Параметры анкеты / чтение | GET, POST /profile, GET /api/profile |
| F3 | Запрос подбора / чтения | GET, POST /matching, POST /api/match, GET /api/match/last |
| F4 | Подтверждение/ошибка доступа | registration, logout, requires_user |
| F5 | Анкета/ошибка | profile_page, api_profile |
| F6 | Выдача/ошибка | matching_page, api_match, api_match_last |
| P1→P2/P3 | ID сессии | Flask session["user_id"] |
| D1↔P1 | Аккаунт, проверка уникальности | users, register_user |
| D2↔P2; D2→P3 | Анкета, профиль по ID | profile(...), profile_for_user |
| D3→P3 | Каталог | load_catalog, catalog |
| P3↔D4 | Запись и последний результат | match_and_save, get_last |
| P3.1→P3.2 | Нормализованные параметры | validate_profile |
| P3.1→P3.3 | Снимок для чтения / статус ошибки | valid_history, error_data |
| P3.2→P3.3 | Ранжированный список или ошибка | rank_universities, match_and_save, error_data |

Все перечисленные потоки реализованы в интегрированной версии; графическое описание — [DFD](dfd.md), описание маршрутов — [API](api.md).

## BPMN

| Задача | Где описана | Реализация / действие человека |
|---|---|---|
| Заполнить анкету | [BPMN-01](bpmn.md) | Абитуриент, /profile |
| Проверить анкету | BPMN-01 | validate(form, integrated=True) |
| Данные верны? | BPMN-01 | Проверка errors, status 400 |
| Исправить данные | BPMN-01 | Действие абитуриента |
| Сохранить анкету | BPMN-01 | canonical_profile, profile |
| Запросить подбор | BPMN-01 | Действие абитуриента, POST /matching |
| Отобрать и ранжировать | BPMN-01 | rank_universities |
| Сохранить / вернуть результат | BPMN-01 | match_and_save, render_template |
| Изучить рекомендации | BPMN-01 | Абитуриент, /matching |

Всё в текущем процессе реализовано или явно обозначено как действие человека. Связанные тесты находятся в [tests/automated](../tests/automated/). Полное соответствие стеку Django/React, второй зарегистрированной роли, полному CRUD и минимуму четырёх самостоятельных предметных сущностей помимо пользователя не заявляется: это ограничения текущей версии, а не завершённые работы.
