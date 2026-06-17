# Frontend qo'llanma — oynalar, tugmalar va API chaqiruvlari

> Frontend dasturchilar uchun: qaysi oyna (ekran) kerak, har tugma **qaysi API'ni** chaqiradi. Backend hali tayyor bo'lmasa ham, shu kontrakt bo'yicha ishlash mumkin (mock bilan).

![Frontend oynalar xaritasi](./img/frontend-screens.png)

---

## 1. Umumiy qoidalar (har ikki ilova uchun)

- Har bir API chaqiruvga `Authorization: Bearer <access_token>` qo'shiladi (login oynasidan tashqari).
- Token saqlash, refresh va HTTP client — **Shared UI** repodan olinadi (kod takrorlanmaydi).
- `401` qaytsa → avtomatik `refresh` → so'rovni qayta yuborish. `403` qaytsa → "ruxsat yo'q" xabari.
- API manzillari `.env` da: `VITE_AUTH_URL`, `VITE_ORDER_URL`, `VITE_RESTAURANT_URL`, `VITE_NOTIFICATION_URL`.
- UI faqat foydalanuvchi `permissions[]` iga mos tugmalarni ko'rsatadi (masalan ADMIN bo'lmasa "rolni o'zgartirish" tugmasi yo'q).

---

## 2. Mijoz ilovasi (Customer Web / Mobile)

| Oyna | Asosiy tugma | Chaqiriladigan API |
|---|---|---|
| **Login / Register** | Kirish | `POST /auth/login` → tokenlarni saqla |
| | Ro'yxatdan o'tish | `POST /auth/register` |
| **Restoranlar ro'yxati** | Ro'yxatni yuklash | `GET /restaurants` |
| | Restoranni ochish | `GET /restaurants/{id}` |
| **Menyu** | Menyuni ko'rish | `GET /restaurants/{id}/menu` |
| | Savatga qo'shish | `POST /cart/items` |
| **Savatcha + Buyurtma** | Savatni ko'rish | `GET /cart` |
| | **Buyurtma berish** | `POST /orders` → `order.created` event |
| **Mening buyurtmalarim** | Ro'yxat | `GET /orders` (faqat o'ziniki) |
| | Holatni kuzatish | `GET /orders/{id}` (polling/refresh) |
| **Bildirishnomalar** | Xabarlar | `GET /notifications` |

### Mijoz oqimi (tugmalar ketma-ketligi)
`Login → Restoranlar → Menyu → Savatga qo'shish → Savatcha → Buyurtma berish → Holatni kuzatish`

---

## 3. Admin panel

> Faqat `ADMIN` roli kira oladi (route guard). Boshqa rol tokeni bilan panel ochilmaydi.

| Oyna | Asosiy tugma | Chaqiriladigan API | Kerakli permission |
|---|---|---|---|
| **Admin login** | Kirish | `POST /auth/login` | — |
| **Foydalanuvchilar** | Ro'yxat | `GET /users` | `user.manage` |
| | Rolni o'zgartirish | `PATCH /users/{id}/role` | `role.manage` |
| **Restoran / Menyu** | Taom qo'shish | `POST /menu-items` | `menu.manage` |
| | Tahrirlash | `PATCH /menu-items/{id}` | `menu.manage` |
| **Barcha buyurtmalar** | Hammasini ko'rish | `GET /orders` | `order.read.all` |
| | Holat / kuryer | `PATCH /orders/{id}/status` | `order.update.status` |

---

## 4. Shared UI (3-Vue dev mas'uliyati)

Bu alohida ilova emas — **kutubxona**. Ikki web ilova undan import qiladi:
- **Auth oqimi:** `login()`, `logout()`, `refresh()`, token saqlash.
- **HTTP client:** har so'rovga token qo'shuvchi, `401` da avtomatik refresh qiluvchi interceptor.
- **`hasPermission('order.create')`** — JWT `permissions[]` asosida tugma ko'rsatish/yashirish.
- **Umumiy komponentlar:** Button, Input, Modal, Table, Toast, Loader, LoginForm.

Shuning uchun Shared UI **birinchi** tayyor bo'lishi foydali — qolgan ikki frontend unga tayanadi.

---

## 5. Maslahat: backend tayyor bo'lmasa
API kontraktlari ([API-CONTRACTS.md](./API-CONTRACTS.md)) aniq bo'lgani uchun, frontend dasturchilar **mock** (soxta) javoblar bilan boshlashlari mumkin. Backend tayyor bo'lgach, faqat `.env` dagi URL'ni almashtirish kifoya.
