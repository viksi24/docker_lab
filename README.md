# Docker Laravel Environment

Окружение для Laravel 12 на Docker Compose.

## Состав

- nginx proxy
- PHP 8.2 FPM Alpine
- MySQL
- phpMyAdmin
- отдельные dev и prod сборки
- переменные окружения в `.env`
- используется `.dockerignore`

## Запуск dev

```bash
cd .deploy/dev
docker compose up -d --build
docker compose exec app php artisan migrate
```

Laravel:

```text
http://localhost:8080
```

phpMyAdmin:

```text
http://localhost:8081
```

## Запуск prod

```bash
cd .deploy/prod
docker compose up -d --build
docker compose exec app php artisan migrate --force
```

Laravel:

```text
http://localhost:8082
```

phpMyAdmin:

```text
http://localhost:8083
```

## Остановка

```bash
docker compose down
```
