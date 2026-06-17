# FoodExpress — Arxitektura hujjatlari (docs)

> **O'quv loyihasi.** Bu repo — butun FoodExpress platformasining **yagona haqiqat manbai** (single source of truth). Kod yo'q; faqat arxitektura, kontraktlar va qoidalar. Har bir stajyor ishni shu reponi o'qishdan boshlaydi.

## 🚀 Yangi boshlovchi shu yerdan boshlasin

1. **[TZ.md](./TZ.md)** — Texnik topshiriq: loyiha nima, kim nima qiladi, talablar.
2. **[REQUEST-FLOW.md](./REQUEST-FLOW.md)** — Requestlar qanday ishlaydi (rasmlar bilan, eng muhim!).
3. **[FRONTEND-GUIDE.md](./FRONTEND-GUIDE.md)** — Frontend oynalar, tugmalar → qaysi API.
4. O'z servisingning README'sini o'qi (havolalar pastda).

## FoodExpress nima?

Taom yetkazib berish platformasi (Glovo / Wolt ko'rinishida, o'quv maqsadida soddalashtirilgan). Maqsad — stajyorlar **mikroservislar**, **alohida autentifikatsiya servisi** va **rol/permission (RBAC)** bilan amaliy tajriba orttirishi.

## Tizim arxitekturasi

![Arxitektura](./img/architecture.png)

## Servislar va jamoa

| Servis | Texnologiya | Repo |
|---|---|---|
| Auth | Node.js / NestJS | [foodexpress-auth](https://github.com/javlonbek16/foodexpress-auth) |
| Order | Java / Spring Boot | [foodexpress-order](https://github.com/javlonbek16/foodexpress-order) |
| Restaurant & Menu | Python / FastAPI | [foodexpress-restaurant-menu](https://github.com/javlonbek16/foodexpress-restaurant-menu) |
| Notification | Python / FastAPI | [foodexpress-notification](https://github.com/javlonbek16/foodexpress-notification) |
| Web — Mijoz | Vue 3 | [foodexpress-web-customer](https://github.com/javlonbek16/foodexpress-web-customer) |
| Web — Admin | Vue 3 | [foodexpress-web-admin](https://github.com/javlonbek16/foodexpress-web-admin) |
| Shared UI | Vue 3 | [foodexpress-shared-ui](https://github.com/javlonbek16/foodexpress-shared-ui) |
| Mobile | Flutter | [foodexpress-mobile](https://github.com/javlonbek16/foodexpress-mobile) |

## Arxitektura tamoyillari (HAMMA UCHUN MAJBURIY)

1. **Database-per-service** — har servis o'z PostgreSQL bazasiga ega. Boshqa servis bazasiga **hech qachon** to'g'ridan-to'g'ri tegmaydi.
2. **Markazlashgan auth, taqsimlangan avtorizatsiya** — JWT'ni faqat **Auth** chiqaradi. Har servis tokenni va `permissions[]` ni **o'zi** tekshiradi.
3. **Sinxron aloqa:** REST / JSON. **Asinxron:** RabbitMQ (`order.created`, `order.status_changed`).
4. **Har servis OpenAPI (Swagger) kontraktiga ega.**

## Hozircha QAMRALMAYDI
- ❌ **API Gateway** — frontend/mobile to'g'ridan-to'g'ri (CORS bilan).
- ❌ **DevOps / CI-CD / deploy** — faqat lokal.

## Barcha hujjatlar

| Fayl | Mazmuni |
|---|---|
| [TZ.md](./TZ.md) | 📋 Texnik topshiriq — loyiha doirasi, talablar, DoD |
| [REQUEST-FLOW.md](./REQUEST-FLOW.md) | 🔄 Requestlar qanday ishlaydi (rasmlar bilan) |
| [FRONTEND-GUIDE.md](./FRONTEND-GUIDE.md) | 🖥️ Frontend oynalar va tugmalar → API |
| [ARCHITECTURE.md](./ARCHITECTURE.md) | ⚙️ Portlar, `.env`, ishga tushirish tartibi |
| [RBAC.md](./RBAC.md) | 🔐 Rollar, permissionlar, matritsa, JWT |
| [EVENTS.md](./EVENTS.md) | 📨 RabbitMQ event kontraktlari |
| [API-CONTRACTS.md](./API-CONTRACTS.md) | 📑 Har servisning asosiy endpointlari |

## Rasmlar (img/)
`architecture.png`, `request-anatomy.png`, `flow-login.png`, `flow-order.png`, `flow-status.png`, `frontend-screens.png`.
