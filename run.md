## 🚀 Запуск проекта

### 📦 Требования

- Docker
- Docker Compose

---

### 🐳 Подготовка

Создай папку `secrets` в корне проекта:

Добавь файлы:
- `db_password.txt`
- `jwt_secret.txt`
- `redis_password.txt`
- `email.txt`
- `email_password.txt`

Каждый файл должен содержать **только значение**, без лишних пробелов и переносов строки.

или

```bash
mkdir -p secrets && \
head -c 32 /dev/urandom | base64 > secrets/db_password.txt && \
head -c 32 /dev/urandom | base64 > secrets/jwt_secret.txt && \
head -c 32 /dev/urandom | base64 > secrets/redis_password.txt && \
echo "test@example.com" > secrets/email.txt && \
head -c 32 /dev/urandom | base64 > secrets/email_password.txt && \
```

### ⚙️ .env файл

Измени `.env` в корне проекта под свои нужды.

---
### ▶️ Запуск
```bash
docker compose up -d --build
```

### 📊 После запуска

| Сервис  | URL                    |
|--------|------------------------|
| Backend | http://localhost:5000 |
| Loki    | http://localhost:3100 |

### 🩺 Проверка работоспособности

```http
GET http://localhost:5000/heartbeat
```

### 🛑 Остановка

```bash
docker compose down
```
---
### 💻 Локальный запуск (без Docker)
Требуется:
- PostgreSQL
- Redis
- OpenTelemetry Collector (опционально)
- Loki (опционально)

```bash
dotnet run
```