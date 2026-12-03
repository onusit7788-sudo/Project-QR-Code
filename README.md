# Training Attendance Management System

Registration and QR-code attendance for training projects.
Stack: Next.js (App Router), Materio MUI template, Prisma, SQLite (dev).

See `docs/DESIGN.md` for the folder structure, API endpoints, ER diagram, and flowcharts.

## Setup

```
cp .env.example .env
npm i @prisma/client qrcode node-cron @yudiel/react-qr-scanner
npm i -D prisma @types/qrcode
npx prisma migrate dev --name init
```

These files are meant to be copied into an existing Materio Next.js project
(`src/` and `prisma/` merge into the project root).
