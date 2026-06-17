# RBAC — Rollar, Permissionlar va JWT

> Bu — avtorizatsiyaning **yagona haqiqat manbai**. Har servis shu jadvalga tayanadi.

## Rollar

| Rol | Kim | Izoh |
|---|---|---|
| `CUSTOMER` | Mijoz | Taom ko'radi, buyurtma beradi |
| `RESTAURANT` | Restoran egasi/xodimi | O'z menyusi va buyurtmalarini boshqaradi |
| `COURIER` | Kuryer | Biriktirilgan buyurtmalarni yetkazadi |
| `ADMIN` | Platforma admini | Hamma narsani boshqaradi |

## Permissionlar

| Permission | Ma'nosi |
|---|---|
| `order.create` | Buyurtma yaratish |
| `order.read.own` | Faqat o'z buyurtmalarini ko'rish |
| `order.read.all` | Hamma buyurtmalarni ko'rish |
| `order.update.status` | Buyurtma holatini o'zgartirish |
| `menu.manage` | Menyu/taom/kategoriya CRUD |
| `restaurant.read` | Restoran ma'lumotlarini ko'rish |
| `user.manage` | Foydalanuvchilarni boshqarish |
| `role.manage` | Rol va permissionlarni boshqarish |

## To'liq RBAC matritsasi (rol × permission)

| Permission \ Rol | CUSTOMER | RESTAURANT | COURIER | ADMIN |
|---|:---:|:---:|:---:|:---:|
| `order.create`        | ✅ | ❌ | ❌ | ✅ |
| `order.read.own`      | ✅ | ✅ | ✅ | ✅ |
| `order.read.all`      | ❌ | ❌ | ❌ | ✅ |
| `order.update.status` | ❌ | ✅ | ✅ | ✅ |
| `menu.manage`         | ❌ | ✅ | ❌ | ✅ |
| `restaurant.read`     | ✅ | ✅ | ✅ | ✅ |
| `user.manage`         | ❌ | ❌ | ❌ | ✅ |
| `role.manage`         | ❌ | ❌ | ❌ | ✅ |

> **Eslatma — `order.read.own` vs `order.read.all`:** RESTAURANT va COURIER "own" orqali faqat o'ziga tegishli buyurtmalarni ko'radi (restoran — o'z restoranidagi, kuryer — o'ziga biriktirilgan). Bu filtrlashni **Order servis** amalga oshiradi, JWT'dagi `userId`/`role` asosida.

## JWT strukturasi

Auth servis **ikki token** chiqaradi: `access_token` (qisqa muddat, ~15 daqiqa) va `refresh_token` (uzoq, ~7 kun).

### Access token — payload namunasi

```json
{
  "sub": "9b2e5c10-3f4a-4f1e-8a2b-1c2d3e4f5a6b",
  "role": "CUSTOMER",
  "permissions": [
    "order.create",
    "order.read.own",
    "restaurant.read"
  ],
  "iat": 1718611200,
  "exp": 1718612100,
  "iss": "foodexpress-auth"
}
```

| Maydon | Ma'nosi |
|---|---|
| `sub` | userId (UUID) — JWT standartida `sub` (subject) |
| `role` | Foydalanuvchi roli (yagona rol) |
| `permissions[]` | Rolga tegishli permissionlar ro'yxati (Auth to'ldiradi) |
| `iat` / `exp` | Yaratilgan / tugash vaqti (unix) |
| `iss` | Token chiqaruvchi — doim `foodexpress-auth` |

### Refresh token
- Faqat `sub` va `exp` saqlaydi (permission yo'q).
- Auth bazasida saqlanadi/tekshiriladi (rotation/blacklist uchun).

## Har servis tokenni qanday tekshiradi

1. `Authorization: Bearer <access_token>` headerdan tokenni oladi.
2. Imzoni **umumiy maxfiy kalit** (`JWT_SECRET`) yoki Auth'ning public kaliti bilan tekshiradi.
3. `exp` o'tmaganini tekshiradi.
4. Endpoint talab qiladigan permission `permissions[]` ichida borligini tekshiradi.
5. Bo'lmasa — `403 Forbidden`. Token yaroqsiz/yo'q bo'lsa — `401 Unauthorized`.

> **Muhim:** Servislar Auth'ga har so'rovda murojaat qilmaydi — tokenni **lokal** tekshiradi (taqsimlangan avtorizatsiya). `JWT_SECRET` barcha servislarga `.env` orqali beriladi (o'quv uchun symmetric HS256 yetarli).
