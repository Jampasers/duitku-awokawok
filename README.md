# Duitku QRIS Dynamic Only — Full Demo (NestJS + Next.js + Tailwind)

## 1) Backend
```bash
cd backend-nestjs
cp .env.example .env
npm install
npm run start:dev
```

## 2) Frontend
```bash
cd frontend-nextjs
cp .env.example .env.local
npm install
npm run dev
```

Open:
- http://localhost:3000/checkout

Notes:
- This demo creates a new Duitku invoice on `/payment/[merchantOrderId]` page load (simple demo).
- In production, store invoice + status in DB; do not recreate on refresh.
