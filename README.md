# Mekanbay 🔧

> Repair shop management app for Android, for car and motorcycle repair shops and mobile mechanics in Latin America and the United States.

**Website:** [mekanbay.com](https://mekanbay.com) · **Status:** free beta for Android

Mekanbay brings a shop's daily operation into one app on the phone: repair orders, diagnosis, PDF estimates, parts inventory, payments, appointments and the service history of every vehicle.

---

## The Problem

Many repair shops still run on paper or on desktop software tied to a single computer. Mekanbay was born in 2023 from the experience of working at a shop like that, with two goals: keep the shop's information available on the phone wherever the work happens, and document every fault in detail, because some problems have no simple fix.

---

## Features

- 📋 **Repair orders** through intake, diagnosis, work and delivery
- 🔍 **Diagnosis** with findings, photos and DTC codes, each linked to the service that fixes it
- 📄 **PDF estimates and diagnosis reports**, shared by WhatsApp or sent by email
- 📦 **Parts inventory** that updates when parts are used on an order, with parts on order and their expected arrival date
- 💵 **Payments**: full or partial, by payment method, with the balance of each order
- 📅 **Appointments** with push reminders
- 🚗 **Customers, fleets and vehicle history**, with date and mileage for every service
- 📊 **Statistics and Excel export** of all the shop's data
- 🌎 **Regional settings**: currency, date format and, in the United States, sales tax

---

## Platforms

| Platform | Status |
|---|---|
| Android app | ✅ Beta |
| iPhone app | 📋 Planned |
| Website ([mekanbay.com](https://mekanbay.com)) | ✅ Live: product information and beta sign-up |

Mekanbay is a mobile app. The website is informational; the shop's work is done in the app.

---

## Tech Stack

### Backend
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

### Mobile
![React Native](https://img.shields.io/badge/React_Native-61DAFB?style=flat-square&logo=react&logoColor=black)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)

### Website
![Astro](https://img.shields.io/badge/Astro-BC52EE?style=flat-square&logo=astro&logoColor=white)
![Cloudflare Pages](https://img.shields.io/badge/Cloudflare_Pages-F38020?style=flat-square&logo=cloudflare&logoColor=white)

### Monorepo
![Turborepo](https://img.shields.io/badge/Turborepo-EF4444?style=flat-square&logo=turborepo&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-F69220?style=flat-square&logo=pnpm&logoColor=white)

---

## Architecture

```
mekanbay/
├── apps/
│   ├── api/          # NestJS REST API with Prisma and PostgreSQL
│   ├── mobile/       # React Native / Expo app (Android)
│   └── web/          # Astro static site for mekanbay.com
└── packages/
    └── types/        # Shared TypeScript types
```

**Key architectural decisions:**
- Modular monolith on the backend: `Controller → Service → Repository` layering
- Shared-database multitenancy with tenant isolation via `workshopId`
- Dual JWT authentication (access token + refresh token)
- Standardized API response structure across all endpoints
- Over-the-air app updates with EAS Update

---

## Author

Built by [@enockjeremi](https://github.com/enockjeremi) — automotive mechanic turned full stack developer.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/enockjeremi/)

---

> *This repository contains only the project overview. The source code is private.*
