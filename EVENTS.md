# RabbitMQ — Event kontraktlari

> Asinxron aloqa. **Order** servis publisher, **Notification** servis (hozircha) yagona consumer.

## Umumiy qoidalar

- **Exchange:** `foodexpress` (type: `topic`)
- **Routing key = event nomi** (masalan `order.created`)
- **Format:** JSON, UTF-8
- Har event'da majburiy konvert maydonlari: `eventId`, `eventType`, `occurredAt`, `version`, `data`.
- `eventId` — UUID (idempotentlik uchun; consumer takror eventni tashlab yuboradi).
- Sana/vaqt — **ISO 8601 UTC** (`2026-06-17T08:30:00Z`).

## Eventlar ro'yxati

| Event | Publisher | Consumer(lar) | Qachon |
|---|---|---|---|
| `order.created` | Order | Notification | Yangi buyurtma yaratilganda |
| `order.status_changed` | Order | Notification | Buyurtma holati o'zgarganda |

---

## `order.created`

```json
{
  "eventId": "f1d2c3b4-a5e6-7890-1234-567890abcdef",
  "eventType": "order.created",
  "occurredAt": "2026-06-17T08:30:00Z",
  "version": 1,
  "data": {
    "orderId": "a1b2c3d4-0000-1111-2222-333344445555",
    "customerId": "9b2e5c10-3f4a-4f1e-8a2b-1c2d3e4f5a6b",
    "restaurantId": "r1000000-0000-0000-0000-000000000001",
    "items": [
      { "menuItemId": "m-101", "name": "Lavash", "qty": 2, "price": 35000 },
      { "menuItemId": "m-205", "name": "Cola 0.5", "qty": 1, "price": 8000 }
    ],
    "totalPrice": 78000,
    "currency": "UZS",
    "status": "CREATED",
    "createdAt": "2026-06-17T08:30:00Z"
  }
}
```

## `order.status_changed`

```json
{
  "eventId": "0987dcba-6543-21fe-dcba-098765432100",
  "eventType": "order.status_changed",
  "occurredAt": "2026-06-17T08:45:00Z",
  "version": 1,
  "data": {
    "orderId": "a1b2c3d4-0000-1111-2222-333344445555",
    "customerId": "9b2e5c10-3f4a-4f1e-8a2b-1c2d3e4f5a6b",
    "courierId": "c2000000-0000-0000-0000-000000000009",
    "oldStatus": "CONFIRMED",
    "newStatus": "DELIVERING",
    "changedAt": "2026-06-17T08:45:00Z"
  }
}
```

## Buyurtma holatlari (status machine)

```
CREATED → CONFIRMED → PREPARING → READY → DELIVERING → DELIVERED
   │                                                       
   └──────────────► CANCELLED  (CREATED yoki CONFIRMED dan)
```

Har o'tish `order.status_changed` event chiqaradi. Ruxsat etilmagan o'tish (masalan `DELIVERED → PREPARING`) — `409 Conflict`.

## Notification consumer mas'uliyati

- `order.created` → mijozga "buyurtmangiz qabul qilindi" xabari.
- `order.status_changed` → har holat o'zgarishi haqida xabar.
- O'quv bosqichida "xabar" = log + DB'ga yozish (real SMS/email mock).
- Idempotentlik: `eventId` bo'yicha takrorlangan eventni o'tkazib yuborish.
