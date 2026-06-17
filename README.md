# FoodExpress — Arxitektura hujjatlari (docs)

> **O'quv loyihasi.** Bu repo — butun FoodExpress platformasining **yagona haqiqat manbai** (single source of truth). Kod yo'q; faqat arxitektura, kontraktlar va qoidalar. Har bir stajyor ishni shu reponi o'qishdan boshlaydi.

## FoodExpress nima?

Taom yetkazib berish platformasi (Glovo / Wolt ko'rinishida, o'quv maqsadida soddalashtirilgan). Maqsad — stajyorlar **mikroservislar**, **alohida autentifikatsiya servisi** va **rol/permission (RBAC)** bilan amaliy tajriba orttirishi.

## Tizim xaritasi

```
   ┌───────────┐   ┌───────────┐   ┌──────────┐
   │ Mijoz Web │   │ Admin Web │   │  Mobile  │   (Vue 3 / Flutter)
   └─────┬─────┘   └─────┬─────┘   └─────┬────┘
         └───────────────┼───────────────┘
                  CORS bilan to'g'ridan-to'g'ri (API Gateway HOZIRCHA YO'Q)
         ┌───────────────┼───────────────────────────┐
         ▼               ▼               ▼            ▼
   ┌──────────┐   ┌──────────┐   ┌──────────────┐  ┌──────────────┐
   │   Auth   │   │  Order   │   │ Restaurant & │  │ Notification │
   │ (NestJS) │   │ (Spring) │   │ Menu (FastAPI)│  │  (FastAPI)   │
   └────┬─────┘   └────┬─────┘   └──────┬───────┘  └──────▲───────┘
        │ PG           │ PG             │ PG               │
        ▼              ▼                ▼                  │
     [auth_db]     [order_db]      [restaurant_db]         │
                       │                                   │
                       └──────────── RabbitMQ ─────────────┘
                          order.created, order.status_changed
```

## Servislar va jamoa

| Servis | Texnologiya | Dev | Repo |
|---|---|---|---|
| Auth | Node.js / NestJS | 1 | [foodexpress-auth](https://github.com/javlonbek16/foodexpress-auth) |
| Order | Java / Spring Boot | 1 | [foodexpress-order](https://github.com/javlonbek16/foodexpress-order) |
| Restaurant & Menu | Python / FastAPI | 1 | [foodexpress-restaurant-menu](https://github.com/javlonbek16/foodexpress-restaurant-menu) |
| Notification | Python / FastAPI | 1 | [foodexpress-notification](https://github.com/javlonbek16/foodexpress-notification) |
| Web — Mijoz | Vue 3 | 1 | [foodexpress-web-customer](https://github.com/javlonbek16/foodexpress-web-customer) |
| Web — Admin | Vue 3 | 1 | [foodexpress-web-admin](https://github.com/javlonbek16/foodexpress-web-admin) |
| Shared UI | Vue 3 | 1 | [foodexpress-shared-ui](https://github.com/javlonbek16/foodexpress-shared-ui) |
| Mobile | Flutter | 1 | [foodexpress-mobile](https://github.com/javlonbek16/foodexpress-mobile) |

## Arxitektura tamoyillari (HAMMA UCHUN MAJBURIY)

1. **Database-per-service** — har servis o'z PostgreSQL bazasiga ega. Boshqa servis bazasiga **hech qachon** to'g'ridan-to'g'ri tegmaydi. Ma'lumot kerak bo'lsa — REST yoki event orqali.
2. **Markazlashgan auth, taqsimlangan avtorizatsiya** — JWT'ni faqat **Auth** chiqaradi. Har servis tokenni va `permissions[]` ni **o'zi** tekshiradi.
3. **Sinxron aloqa:** REST / JSON. **Asinxron:** RabbitMQ (`order.created`, `order.status_changed`).
4. **Har servis OpenAPI (Swagger) kontraktiga ega** va uni shu repodagi kontraktga moslaydi.

## Hozircha QAMRALMAYDI (keyinroq)

- ❌ **API Gateway** — hozircha yo'q. Frontend/mobile to'g'ridan-to'g'ri servislarga (CORS bilan) murojaat qiladi.
- ❌ **DevOps / CI-CD / deploy** — faqat lokal ishlash.

## Hujjatlar

| Fayl | Mazmuni |
|---|---|
| [ARCHITECTURE.md](./ARCHITECTURE.md) | Umumiy arxitektura, portlar, lokal ishga tushirish tartibi |
| [RBAC.md](./RBAC.md) | Rollar, permissionlar, to'liq matritsa, JWT strukturasi |
| [EVENTS.md](./EVENTS.md) | RabbitMQ event nomlari va payload kontraktlari |
| [API-CONTRACTS.md](./API-CONTRACTS.md) | Har servisning asosiy endpointlari (qisqa) |

## Stajyor uchun o'rganish maqsadi

Bu loyihada siz quyidagilarni amalda o'rganasiz: mikroservis chegaralari, JWT asosida autentifikatsiya/avtorizatsiya, RBAC, servislararo REST va event-driven aloqa, OpenAPI kontrakt asosida ishlash.
