# Arxitektura — texnik tafsilotlar

## Lokal portlar (kelishilgan)

| Servis | Port | Swagger |
|---|---|---|
| Auth | `3001` | `http://localhost:3001/docs` |
| Order | `8081` | `http://localhost:8081/swagger-ui.html` |
| Restaurant & Menu | `8001` | `http://localhost:8001/docs` |
| Notification | `8002` | `http://localhost:8002/docs` |
| Web — Mijoz | `5173` | — |
| Web — Admin | `5174` | — |
| Shared UI (Storybook) | `6006` | — |
| PostgreSQL (auth) | `5432` | — |
| PostgreSQL (order) | `5433` | — |
| PostgreSQL (restaurant) | `5434` | — |
| PostgreSQL (notification) | `5435` | — |
| RabbitMQ | `5672` / UI `15672` | — |

> Portlar tavsiya — kelishilgan holda o'zgartirish mumkin, lekin `foodexpress-docs` da yangilang.

## Database-per-service

Har servis o'z bazasiga ega va boshqasinikiga **tegmaydi**:

| Servis | Baza |
|---|---|
| Auth | `auth_db` |
| Order | `order_db` |
| Restaurant & Menu | `restaurant_db` |
| Notification | `notification_db` |

Ma'lumot kerak bo'lsa: sinxron — REST chaqiruv; asinxron — RabbitMQ event. **JOIN orqali boshqa baza yo'q.**

## Aloqa turlari

- **Sinxron (REST/JSON):** masalan Order → Restaurant ("bu menu item mavjudmi, narxi qancha?").
- **Asinxron (RabbitMQ):** Order → Notification (eventlar). Qarang: [EVENTS.md](./EVENTS.md).

## Lokal ishga tushirish tartibi (tavsiya)

1. Infratuzilma: PostgreSQL (har servisga alohida baza) + RabbitMQ (Docker Compose bilan lokal).
2. **Auth** (3001) — birinchi, chunki token kerak.
3. **Restaurant & Menu** (8001) — menyu ma'lumotlari.
4. **Order** (8081) — Auth va Restaurant'ga bog'liq.
5. **Notification** (8002) — RabbitMQ'ni tinglaydi.
6. Frontendlar (5173/5174) va Mobile.

## Umumiy `.env` kalitlari (kelishilgan nomlar)

```
JWT_SECRET=...          # barcha servislarda BIR XIL (HS256)
JWT_ACCESS_TTL=900      # 15 daqiqa (sekund)
JWT_REFRESH_TTL=604800  # 7 kun
RABBITMQ_URL=amqp://guest:guest@localhost:5672
DATABASE_URL=postgres://user:pass@localhost:PORT/DB_NAME
```

## Xatolik formati (barcha servislar uchun yagona)

```json
{
  "error": {
    "code": "FORBIDDEN",
    "message": "order.create permission talab qilinadi",
    "timestamp": "2026-06-17T08:30:00Z"
  }
}
```

Standart HTTP kodlar: `400` (validatsiya), `401` (token yo'q/yaroqsiz), `403` (permission yetmaydi), `404`, `409` (holat ziddiyati), `500`.
