# Kittygram

[![Kittygram CI/CD](https://github.com/Ivan-Zhilyaev/kittygram_final/actions/workflows/main.yml/badge.svg)](https://github.com/Ivan-Zhilyaev/kittygram_final/actions/workflows/main.yml)

## Описание проекта

Kittygram — это веб-приложение для публикации и обсуждения фотографий котиков.

Пользователи могут загружать фото, ставить лайки и комментировать.

Проект состоит из:

- Backend — Django REST Framework API
- Frontend — React.js приложение
- Gateway — Nginx для маршрутизации и раздачи статики
- База данных — PostgreSQL

## Стек технологий

### Backend

- Python 3.12
- Django 5.1.1
- Django REST Framework 3.15.2
- Djoser (аутентификация)
- PostgreSQL 13.10
- Gunicorn

### Frontend

- React 18
- Node.js 18

### Инфраструктура

- Docker / Docker Compose
- Nginx
- GitHub Actions (CI/CD)
- Docker Hub

## Как развернуть проект локально

### 1. Клонировать репозиторий

    git clone https://github.com/Ivan-Zhilyaev/kittygram_final.git
    cd kittygram_final

### 2. Создать виртуальное окружение

    python3 -m venv venv
    source venv/bin/activate

Для Windows:

    venv\Scripts\activate

### 3. Установить зависимости

    pip install -r backend/requirements.txt

### 4. Создать .env файл

Скопируйте `.env.example` в `.env` и заполните:

    POSTGRES_DB=kittygram
    POSTGRES_USER=kittygram_user
    POSTGRES_PASSWORD=your_password
    DB_NAME=kittygram
    DB_USER=kittygram_user
    DB_PASSWORD=your_password
    DB_HOST=db
    DB_PORT=5432
    SECRET_KEY=your_secret_key
    DEBUG=True
    DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1

### 5. Запустить через Docker Compose

    docker compose up -d

### 6. Выполнить миграции и собрать статику

    docker compose exec backend python manage.py migrate
    docker compose exec backend python manage.py collectstatic --noinput
    docker compose exec backend cp -r /app/collected_static/. /backend_static/static/

### 7. Открыть приложение

- Frontend: http://localhost:9000
- Admin: http://localhost:9000/admin
- API: http://localhost:9000/api

## Как заполнить .env

Создайте файл `.env` в корне проекта со следующими переменными:

| Переменная | Описание | Пример |
|------------|----------|--------|
| POSTGRES_DB | Имя базы данных | kittygram |
| POSTGRES_USER | Пользователь PostgreSQL | kittygram_user |
| POSTGRES_PASSWORD | Пароль пользователя | your_password |
| DB_NAME | Имя базы для Django | kittygram |
| DB_USER | Пользователь БД для Django | kittygram_user |
| DB_PASSWORD | Пароль БД для Django | your_password |
| DB_HOST | Хост базы данных | db |
| DB_PORT | Порт базы данных | 5432 |
| SECRET_KEY | Секретный ключ Django | your_secret_key_here |
| DEBUG | Режим отладки | True или False |
| DJANGO_ALLOWED_HOSTS | Разрешенные хосты | localhost,127.0.0.1 |

## Деплой на сервер

Проект автоматически деплоится на сервер при пуше в ветку `main` с помощью GitHub Actions.

### Требования к серверу

- Установленный Docker и Docker Compose
- Настроенный Nginx (с SSL)
- Папка `~/kittygram` с `.env` файлом

### Процесс деплоя

1. Запуск тестов (backend + frontend)
2. Сборка и пуш образов на Docker Hub
3. Обновление контейнеров на сервере
4. Применение миграций
5. Сбор статики
6. Отправка уведомления в Telegram

## Автор

**Иван Жиляев**

- GitHub: [@Ivan-Zhilyaev](https://github.com/Ivan-Zhilyaev)

## Лицензия

MIT License