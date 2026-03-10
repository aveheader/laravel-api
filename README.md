# Laravel Task Manager API

Небольшой pet-проект REST API для управления задачами на Laravel 12.

Проект был сделан как практическая реализация API-сервиса: CRUD для задач, валидация входных данных, JSON-ответы, Docker-окружение и базовое тестирование.

Не претендует на production-ready task tracker, но показывает базовый подход к разработке API на Laravel: маршруты, контроллеры, Form Request, API Resource, модель и тесты.

## Что реализовано

- получение списка задач
- получение задачи по id
- создание задачи
- обновление задачи
- удаление задачи
- валидация входных данных
- единообразные JSON-ответы
- Docker-окружение для запуска проекта
- тесты

API доступно по адресу:

```text
http://localhost
```

## Стек

- PHP 8.2
- Laravel 12
- Eloquent ORM
- MySQL
- Docker / Docker Compose
- Pest
- Laravel Pint

## Структура задачи

Сущность `Task` содержит:

- `title`
- `description`
- `status`

Поддерживаемые статусы:

- `pending`
- `in_progress`
- `completed`

## API Endpoints

### Получить список задач

```http
GET /api/tasks
```

Пример ответа:

```json
[
  {
    "id": 1,
    "title": "Задача 1",
    "description": "Описание задачи 1",
    "status": "pending",
    "created_at": "2025-09-28T12:03:53+00:00",
    "updated_at": "2025-09-28T12:03:53+00:00"
  },
  {
    "id": 2,
    "title": "Задача 2",
    "description": "Описание задачи 2",
    "status": "pending",
    "created_at": "2025-09-28T12:04:10+00:00",
    "updated_at": "2025-09-28T12:04:10+00:00"
  }
]
```

### Создать задачу

```http
POST /api/tasks
```

Тело запроса:

```json
{
  "title": "Новая задача",
  "description": "Описание задачи",
  "status": "pending"
}
```

Пример ответа:

```json
{
  "id": 1,
  "title": "Новая задача",
  "description": "Описание задачи",
  "status": "pending",
  "created_at": "2025-09-28T12:03:53+00:00",
  "updated_at": "2025-09-28T12:03:53+00:00"
}
```

### Получить задачу по id

```http
GET /api/tasks/{id}
```

Пример ответа:

```json
{
  "id": 1,
  "title": "Задача 1",
  "description": "Описание задачи 1",
  "status": "pending",
  "created_at": "2025-09-28T12:03:53+00:00",
  "updated_at": "2025-09-28T12:03:53+00:00"
}
```

### Обновить задачу

```http
PUT /api/tasks/{id}
```

Тело запроса:

```json
{
  "title": "Новый заголовок задачи 1",
  "description": "Новое описание задачи 1",
  "status": "completed"
}
```

Пример ответа:

```json
{
  "id": 1,
  "title": "Новый заголовок задачи 1",
  "description": "Новое описание задачи 1",
  "status": "completed",
  "created_at": "2025-09-28T12:03:53+00:00",
  "updated_at": "2025-09-28T12:04:53+00:00"
}
```

### Удалить задачу

```http
DELETE /api/tasks/{id}
```

Пример ответа:

```text
204 No Content
```

## Валидация

- `title` — обязательное поле, строка, от 3 до 255 символов
- `description` — необязательное поле, строка, до 1000 символов
- `status` — необязательное поле, одно из значений: `pending`, `in_progress`, `completed`

## Коды ответов

- `200` — успешный запрос
- `201` — ресурс создан
- `204` — ресурс удалён
- `422` — ошибка валидации
- `500` — внутренняя ошибка сервера

## Запуск проекта

### Первый запуск

Поднять контейнеры и установить зависимости:

```bash
docker compose up -d --build
docker compose exec php bash -c "composer setup"
```

### Последующие запуски

```bash
docker compose up -d
```

## Полезные команды

Запуск тестов:

```bash
docker compose exec php php artisan test
```

Применить миграции:

```bash
docker compose exec php php artisan migrate
```

Остановить контейнеры:

```bash
docker compose down
```

## Что использовано в проекте

В проекте использованы:

- API routes
- Eloquent model
- Form Request для валидации
- API Resource для формирования ответов
- тесты
- Docker-окружение

## Что хотел показать этим проектом

Этим проектом хотел отработать на практике:

- разработку REST API на Laravel
- CRUD-операции через контроллеры
- валидацию входных данных
- формирование JSON-ответов
- запуск приложения в Docker
- базовое тестирование API

## Возможные улучшения

Что можно добавить дальше:

- пагинацию списка задач
- фильтрацию по статусу
- сортировку
- поиск по названию
- аутентификацию
- Swagger / OpenAPI документацию
- более полное тестовое покрытие
- versioning API

## Дополнительная информация

Docker-окружение взято за основу из шаблона:

[refactorian/laravel-docker](https://github.com/refactorian/laravel-docker)

## Автор

GitHub: https://github.com/aveheader
