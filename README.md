# Souqi Unified Marketplace

نسخه یکپارچه پروژه سوقی: فارسی، عربی و English؛ RTL/LTR؛ Marketplace؛ OTP؛ جستجو؛ پنل مدیریت؛ پیام؛ گزارش؛ پرداخت و آگهی ویژه؛ Responsive؛ Docker.

## اجرا با Docker

```bash
cp .env.example .env
docker compose up --build
```

سپس:
- Web: `http://localhost:3000`
- PostgreSQL: `localhost:5432`

## اجرا بدون Docker

```bash
npm install
cp .env.example .env
npx prisma generate
npx prisma migrate dev --name unified
npx tsx prisma/seed.ts
npm run dev
```

## APIهای اصلی

- `GET /api/health`
- `POST /api/auth/request-otp`
- `POST /api/auth/verify-otp`
- `GET /api/listings`
- `POST /api/listings`
- `GET /api/listings/:id`
- `POST /api/uploads`
- `POST/DELETE /api/favorites`
- `GET/POST /api/messages`
- `POST /api/reports`
- `GET /api/reports` (admin)
- `GET /api/payments/plans`
- `POST /api/payments/create`
- `POST /api/payments/webhook`
- `PATCH /api/admin/listings/:id/status`

## زبان‌ها

- `/fa`
- `/ar`
- `/en`

رابط اصلی نیز Responsive است و می‌تواند بر اساس زبان RTL/LTR شود.

## نکته Production

OTP در این نسخه برای توسعه به‌صورت in-memory است و در حالت توسعه `devOtp` برمی‌گرداند. برای انتشار واقعی باید Redis + سرویس SMS + session امن HttpOnly اضافه شود.

آپلود تصویر در این نسخه local (`public/uploads`) است. برای Production از S3-compatible object storage/CDN استفاده کنید.

پرداخت در این نسخه provider-agnostic است و webhook امضاشده دارد؛ اتصال به درگاه هر کشور باید در adapter جداگانه انجام شود.

قبل از انتشار عمومی: rate limiting، WAF، virus/image scanning، backup، observability، تست E2E، مدیریت secrets و قوانین حقوقی کشور مقصد الزامی است.
