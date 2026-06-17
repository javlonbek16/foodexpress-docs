# Requestlar qanday ishlaydi (rasmlar bilan)

> Bu hujjat eng ko'p savol tug'iladigan narsani tushuntiradi: **so'rov (request) nima, JWT qayerda, servis nimani tekshiradi, oqim qanday ketadi.** Hech qanday ortiqcha nazariya — faqat amaliyot.

---

## 1. So'rov (request) nima?

Frontend (yoki mobil) serverga "so'rov" yuboradi, server "javob" qaytaradi. Har so'rov 3 qismdan iborat: **metod + URL**, **headers**, **body**.

![Request anatomiyasi](./img/request-anatomy.png)

### Eng muhim 3 narsa
1. **Metod** — nima qilmoqchimiz:
   - `GET` — ma'lumot **olish** (body yo'q).
   - `POST` — yangi narsa **yaratish**.
   - `PATCH/PUT` — **o'zgartirish**.
   - `DELETE` — **o'chirish**.
2. **`Authorization: Bearer <token>`** header — bu **kimligingizni** isbotlaydi. Login'dan keyin olingan `access_token` shu yerga qo'yiladi. Token bo'lmasa → `401`.
3. **Body (JSON)** — faqat `POST/PATCH/PUT` da. Yuborilayotgan ma'lumot.

### Javob (response) — status kodlar
| Kod | Ma'nosi |
|---|---|
| `200` / `201` | ✅ Muvaffaqiyat / yaratildi |
| `400` | ❌ Noto'g'ri ma'lumot (validatsiya) |
| `401` | ❌ Token yo'q yoki yaroqsiz |
| `403` | ❌ Token bor, lekin **ruxsat** (permission) yetmaydi |
| `404` | ❌ Topilmadi |
| `409` | ❌ Holat ziddiyati (masalan noto'g'ri status o'tishi) |

---

## 2. Login va token oqimi

Birinchi qadam — login qilib **token olish**. Keyin har so'rovga shu tokenni qo'shamiz.

![Login oqimi](./img/flow-login.png)

**Qadamma-qadam:**
1. Frontend `POST /auth/login` ga email+parol yuboradi.
2. Auth parolni tekshiradi.
3. Ikki token qaytadi: `access_token` (~15 daqiqa) va `refresh_token` (~7 kun).
4. Frontend tokenlarni saqlaydi.
5. Boshqa servisga so'rovda `Authorization: Bearer <access_token>` qo'shiladi.
6. O'sha servis tokenni **o'zi lokal tekshiradi** (Auth'ga bormaydi!) — imzo, muddat, permission.
7. To'g'ri bo'lsa ma'lumot, bo'lmasa `401`/`403`.
8. `access_token` muddati tugasa — `POST /auth/refresh` orqali yangisini olamiz (qayta login qilmasdan).

> **Nega har servis o'zi tekshiradi?** Bu "taqsimlangan avtorizatsiya" deyiladi — tezroq va Auth ortiqcha yuklanmaydi. Buning uchun barcha servislarda bir xil `JWT_SECRET` bo'ladi.

JWT ichida nima borligini ko'rish → [RBAC.md](./RBAC.md#jwt-strukturasi).

---

## 3. Buyurtma yaratish oqimi (event bilan)

Bu — bir nechta servis birga ishlaydigan eng muhim oqim.

![Buyurtma oqimi](./img/flow-order.png)

**Qadamma-qadam:**
1. Mijoz `POST /orders` yuboradi (Bearer token bilan).
2. Order servis JWT'ni va `order.create` permissionни tekshiradi.
3. Order → Restaurant servisдан taom narxi/mavjudligini **REST orqali** so'raydi.
4. Restaurant javob qaytaradi.
5. Order buyurtmani `order_db` ga yozadi (`status=CREATED`).
6. Order RabbitMQ'ga **`order.created`** eventini chiqaradi (publish).
7. Mijozga `201 {orderId}` qaytadi — mijoz kutib turmaydi.
8. RabbitMQ eventни **Notification** servisga yetkazadi.
9. Notification xabarni `notification_db` ga yozadi va mijozga bildiradi.

> **Sinxron vs asinxron:** 1–5 qadamlar **sinxron** (mijoz javobni kutadi). 6–9 qadamlar **asinxron** (orqa fonda, mijoz kutmaydi). Shuning uchun buyurtma tez tasdiqlanadi.

Event payloadlari (aniq JSON) → [EVENTS.md](./EVENTS.md).

---

## 4. Buyurtma holati o'zgarishi

Restoran taom tayyorlaganda yoki kuryer yetkazganda holat o'zgaradi va mijozga xabar boradi.

![Holat o'zgarishi](./img/flow-status.png)

1. Restoran/kuryer `PATCH /orders/{id}/status` yuboradi.
2. Order `order.update.status` permissionни va **status machine**ни tekshiradi (noto'g'ri o'tish → `409`).
3. `order.status_changed` event chiqadi.
4. Frontendga yangi status qaytadi.
5–6. Notification eventни oladi va mijozga "holat o'zgardi" deb xabar beradi.

**Status machine:** `CREATED → CONFIRMED → PREPARING → READY → DELIVERING → DELIVERED` (yoki `CANCELLED`).

---

## 5. Tez-tez beriladigan savollar

**S: Tokenни qayerga qo'yaman?**
J: Har so'rovning headeriga: `Authorization: Bearer <access_token>`.

**S: 401 va 403 farqi nima?**
J: `401` — token yo'q/yaroqsiz (kim ekanligingiz noma'lum). `403` — kim ekanligingiz ma'lum, lekin bu amalga **ruxsatingiz yo'q**.

**S: Bir servis boshqasining bazasidan o'qisa bo'ladimi?**
J: **Yo'q.** Faqat REST so'rov yoki event orqali. Bu qoida — database-per-service.

**S: Frontend qaysi manzilga so'rov yuboradi?**
J: To'g'ridan-to'g'ri tegishli servisga (Gateway yo'q): Auth `:3001`, Order `:8081`, Restaurant `:8001`, Notification `:8002`.
