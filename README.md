

# Бэкенд-сервис для системы агентов диагностики и управления командами.

## 🧩 Стек технологий

- **C# / .NET 8**
- **ASP.NET Core**
- **Entity Framework Core**
- **SignalR** — realtime взаимодействие:
  - frontend ↔ backend  
  - backend ↔ agents
- **PostgreSQL** — основная база данных
- **Redis** — кратковременные сущности 
- **Hangfire** — очередь фоновых задач
- **OpenTelemetry** — сбор логов и метрик
- **Grafana Loki** — хранение логов
- **SMTP (MailKit)** — отправка почты

## 🚀 Запуск проекта

 - **[run.md](./run.md)**
---

## 📬 Email система


**Схема работы:**

1. API ставит задачу в очередь
2. Hangfire обрабатывает её
3. Письмо отправляется в фоне через SMTP


---

## 🔐 Аутентификация

Используется JWT:

- Access Token 
- Refresh Token 
- Cookies для хранения

Дополнительно:
- подтверждение email
- сброс пароля через email

---

## 📡 Логирование и мониторинг

1. Агенты отправляют логи в **backend** по вебсокету
2. Backend экспортирует их в **OpenTelemetry Collector** по gRPC
3. Collector обрабатывает и отправляет в **Loki**

---

## 🔑 Конфигурация

Подробно: **[configuration.md](./configuration.md)**