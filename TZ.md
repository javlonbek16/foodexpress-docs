# Texnik Topshiriq (TZ) — FoodExpress

> Bu hujjat — loyihaning **rasmiy topshirig'i**. Har bir stajyor ishni boshlashdan oldin shuni to'liq o'qishi shart. Maqsad: hech kim "nima qilishim kerakligini tushunmadim" demasin.

---

## 1. Loyiha haqida (oddiy tilda)

FoodExpress — **taom yetkazib berish** platformasi (Wolt / Glovo ko'rinishida, lekin o'quv maqsadida soddalashtirilgan). Mijoz ilovadan restoran tanlaydi, taom buyurtma qiladi, kuryer yetkazadi.

Biz buni **bitta katta dastur** qilib emas, **mikroservislar** ko'rinishida quramiz — ya'ni har bir vazifa alohida kichik servis. Bu sizga real ish joyidagi arxitekturani o'rgatadi.

**Asosiy o'quv maqsadi:** mikroservislar, JWT autentifikatsiya, RBAC (rol/ruxsat), servislararo aloqa (REST + RabbitMQ).

---

## 2. Loyiha doirasi (scope)

### Kiradi ✅
- 4 ta backend servis: Auth, Order, Restaurant & Menu, Notification.
- 3 ta frontend (Vue 3): Mijoz, Admin, Shared UI.
- 1 ta mobil ilova (Flutter): Mijoz.
- JWT (access + refresh), RBAC, RabbitMQ eventlar, har servisda alohida PostgreSQL.

### Kirmaydi ❌ (keyinroq)
- **API Gateway** — hozircha YO'Q. Frontend/mobile to'g'ridan-to'g'ri servislarga murojaat qiladi (CORS bilan).
- **DevOps / CI-CD / deploy** — hozircha faqat lokal kompyuterda ishlaydi.
- To'lov tizimi, real SMS/email, xarita/geolokatsiya — bu bosqichda yo'q.

---

## 3. Foydalanuvchi rollari

| Rol | Kim | Nima qila oladi |
|---|---|---|
| `CUSTOMER` | Mijoz | Menyu ko'radi, buyurtma beradi, o'z buyurtmasini kuzatadi |
| `RESTAURANT` | Restoran | O'z menyusini boshqaradi, buyurtma holatini o'zgartiradi |
| `COURIER` | Kuryer | Biriktirilgan buyurtmani yetkazadi, holatni yangilaydi |
| `ADMIN` | Admin | Hamma narsani boshqaradi (foydalanuvchi, rol, restoran, buyurtma) |

To'liq ruxsatlar jadvali → [RBAC.md](./RBAC.md).

---

## 4. Tizim arxitekturasi

![Arxitektura](./img/architecture.png)

**Tamoyillar (majburiy):**
1. **Database-per-service** — har servis faqat o'z bazasiga tegadi. Boshqasiникiga to'g'ridan-to'g'ri ulanmaydi.
2. **Markazlashgan auth** — JWT'ni faqat Auth chiqaradi; har servis tokenni o'zi tekshiradi.
3. **Sinxron aloqa:** REST/JSON. **Asinxron:** RabbitMQ.
4. Har servis OpenAPI (Swagger) kontraktiga ega.

To'liq texnik tafsilot (portlar, `.env`, ishga tushirish) → [ARCHITECTURE.md](./ARCHITECTURE.md).

---

## 5. Servislar va funksional talablar

### 5.1 Auth (NestJS, :3001)
Ro'yxatdan o'tish, login, JWT (access+refresh), RBAC, foydalanuvchi/rol boshqaruvi.
**Batafsil:** [foodexpress-auth README](https://github.com/javlonbek16/foodexpress-auth).

### 5.2 Order (Spring Boot, :8081)
Savatcha, buyurtma yaratish, status machine, kuryer biriktirish, `order.created`/`order.status_changed` eventlar.
**Batafsil:** [foodexpress-order README](https://github.com/javlonbek16/foodexpress-order).

### 5.3 Restaurant & Menu (FastAPI, :8001)
Restoran, kategoriya, menyu, taom CRUD. Order uchun ichki narx/mavjudlik endpointi.
**Batafsil:** [foodexpress-restaurant-menu README](https://github.com/javlonbek16/foodexpress-restaurant-menu).

### 5.4 Notification (FastAPI, :8002)
RabbitMQ eventlarni tinglaydi, foydalanuvchiga xabar (log/DB mock), idempotentlik.
**Batafsil:** [foodexpress-notification README](https://github.com/javlonbek16/foodexpress-notification).

### 5.5 Frontendlar
- **Mijoz Web** (Vue 3, :5173) — restoran ko'rish, buyurtma, holat.
- **Admin Web** (Vue 3, :5174) — foydalanuvchi/rol/restoran/buyurtma boshqaruvi.
- **Shared UI** (Vue 3) — umumiy komponentlar + login/HTTP qatlami.
- **Mobile** (Flutter) — mijoz ilovasi.

Frontend oqimi va oynalar → [FRONTEND-GUIDE.md](./FRONTEND-GUIDE.md).

---

## 6. Funksional bo'lmagan talablar
- **Xavfsizlik:** parol hash (bcrypt/argon2), JWT imzo tekshiruvi, ruxsatsiz amal `403`.
- **Validatsiya:** har kirish ma'lumoti tekshiriladi (`400` qaytadi).
- **Xatolik formati:** barcha servislarda yagona ([ARCHITECTURE.md](./ARCHITECTURE.md)).
- **Hujjat:** har servis Swagger/OpenAPI bilan.
- **CORS:** frontend domenlariga ruxsat (Gateway yo'qligi sababli).

---

## 7. Requestlar qanday ishlaydi (muhim!)
Internlar uchun alohida hujjat: [REQUEST-FLOW.md](./REQUEST-FLOW.md) — rasmlar bilan tushuntirilgan:
har bir so'rovning tuzilishi, JWT qanday uzatiladi, login/buyurtma oqimi.

---

## 8. Tayyor deb hisoblanish mezoni (Definition of Done)
Har servis uchun:
- ✅ README'dagi barcha funksional talablar bajarilgan.
- ✅ Swagger to'liq va kontraktga mos.
- ✅ JWT tekshiruvi va RBAC ishlaydi.
- ✅ Lokalda boshqa servislar bilan birga ishlaydi (uchidan-uchiga oqim).
- ✅ README'dagi "Acceptance criteria" bandlarining hammasi qondiriladi.

---

## 9. Boshlash tartibi (har dev uchun)
1. `foodexpress-docs` ni to'liq o'qi (ayniqsa bu TZ, RBAC, EVENTS, REQUEST-FLOW).
2. O'z reponga contributor sifatida qo'shilganingni qabul qil.
3. README'dagi talablar va acceptance criteria bo'yicha ishni rejalashtir.
4. Savol bo'lsa — avval `foodexpress-docs` da javob bor-yo'qligini tekshir.
