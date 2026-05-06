# Task API (Flask)

Простое REST API для списка задач (todo) без авторизации. Данные хранятся в **PostgreSQL**.

## Запуск локально (без Docker)

1. Установите PostgreSQL и создайте базу, либо поднимите контейнер `postgres`.
2. Python 3.12+ и виртуальное окружение:

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

3. Задайте строку подключения SQLAlchemy (драйвер `psycopg2`):

```bash
export DATABASE_URL="postgresql+psycopg2://USER:PASSWORD@localhost:5432/DBNAME"
```

4. Запуск сервера разработки:

```bash
flask --app app run --debug
```

Или через gunicorn (как в контейнере):

```bash
gunicorn -w 2 -b 0.0.0.0:5000 app:app
```

## Переменные окружения

| Переменная       | Описание                                      |
|------------------|-----------------------------------------------|
| `DATABASE_URL`   | Обязательна. URI для SQLAlchemy + psycopg2.   |

## Эндпоинты

| Метод  | Путь                 | Тело запроса (JSON)     | Ответ        |
|--------|----------------------|-------------------------|--------------|
| `GET`  | `/api/tasks`         | —                       | Список задач |
| `POST` | `/api/tasks`         | `{ "title": "..." }`    | `201` + задача |
| `PATCH`| `/api/tasks/<id>`    | `{ "done": true }` и/или `{ "title": "..." }` | Обновлённая задача |
| `DELETE`| `/api/tasks/<id>`   | —                       | `204`        |
| `GET`  | `/api/health`        | —                       | `{ "status": "ok" }` |

Формат задачи в JSON: `{ "id", "title", "done", "created_at" }`.

## Docker

В этом репозитории **нет** `Dockerfile` — его нужно написать самостоятельно по заданию лабораторной работы (образ Python, установка зависимостей, команда запуска `gunicorn` на `0.0.0.0:5000`).
