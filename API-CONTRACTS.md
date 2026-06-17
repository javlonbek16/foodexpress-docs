# API kontraktlari — qisqa ko'rinish

> Har servisning **asosiy** endpointlari. To'liq kontrakt har servisning o'z Swagger/OpenAPI hujjatида. Bu yerda — kelishilgan umumiy ko'rinish.

## Auth (`:3001`)

| Method | Path | Permission | Tavsif |
|---|---|---|---|
| POST | `/auth/register` | — | Ro'yxatdan o'tish |
| POST | `/auth/login` | — | Login → access + refresh token |
| POST | `/auth/refresh` | — | Refresh token → yangi access token |
| POST | `/auth/logout` | auth | Refresh tokenni bekor qilish |
| GET | `/auth/me` | auth | Joriy foydalanuvchi profili |
| GET | `/users` | `user.manage` | Foydalanuvchilar ro'yxati (admin) |
| PATCH | `/users/{id}/role` | `role.manage` | Rolni o'zgartirish |

## Order (`:8081`)

| Method | Path | Permission | Tavsif |
|---|---|---|---|
| POST | `/cart/items` | `order.create` | Savatga qo'shish |
| GET | `/cart` | `order.create` | Savatni ko'rish |
| POST | `/orders` | `order.create` | Buyurtma yaratish (→ `order.created` event) |
| GET | `/orders` | `order.read.own` / `order.read.all` | Buyurtmalar (rolga qarab filtr) |
| GET | `/orders/{id}` | `order.read.own` / `order.read.all` | Bitta buyurtma |
| PATCH | `/orders/{id}/status` | `order.update.status` | Holatni o'zgartirish (→ event) |
| POST | `/orders/{id}/assign-courier` | `order.update.status` | Kuryer biriktirish |

## Restaurant & Menu (`:8001`)

| Method | Path | Permission | Tavsif |
|---|---|---|---|
| GET | `/restaurants` | `restaurant.read` | Restoranlar ro'yxati |
| GET | `/restaurants/{id}` | `restaurant.read` | Bitta restoran |
| POST | `/restaurants` | `menu.manage` | Restoran yaratish |
| GET | `/restaurants/{id}/menu` | `restaurant.read` | Restoran menyusi |
| POST | `/menu-items` | `menu.manage` | Taom qo'shish |
| PATCH | `/menu-items/{id}` | `menu.manage` | Taomni tahrirlash |
| GET | `/categories` | `restaurant.read` | Kategoriyalar |

## Notification (`:8002`)

> Asosan event consumer. Tashqi API minimal.

| Method | Path | Permission | Tavsif |
|---|---|---|---|
| GET | `/notifications` | `order.read.own` | Foydalanuvchi xabarlari |
| GET | `/health` | — | Sog'liq tekshiruvi |

> Bu jadval — boshlang'ich kelishuv. Har jamoa o'z servisini ishlab chiqqach, o'z reposidagi README/Swagger bilan moslaydi va shu hujjatga PR orqali yangilanish kiritadi.
