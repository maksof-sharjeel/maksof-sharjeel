# RiseX — Full-Stack Investment Platform

A production-grade investment platform built with **Next.js 16**, **Prisma** and **PostgreSQL** — covering the full lifecycle of an investment product: package browsing, multi-method deposits with proof-of-payment verification, automated daily profit distribution, a multi-tier referral system, withdrawals with admin approval, and a 16-module admin back office.

**Live demo → [risex-dev-ten.vercel.app](https://risex-dev-ten.vercel.app)**

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-5.15-2D3748?logo=prisma)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)

---

## Table of contents

- [Overview](#overview)
- [Features](#features)
- [Tech stack](#tech-stack)
- [How the profit engine works](#how-the-profit-engine-works)
- [Data model](#data-model)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Environment variables](#environment-variables)
- [Scripts](#scripts)
- [Deployment](#deployment)

---

## Overview

RiseX lets users invest in time-bound packages that pay a fixed daily return. Money flows through the system in a way that has to stay correct under concurrency and repeated execution, so the codebase is built around three ideas:

- **Every balance change is double-entried.** Wallets are never mutated without a matching `Transaction` row, giving a full audit trail across 7 transaction types.
- **The profit job is idempotent.** It can run every minute, be retried, or be triggered manually — a given investment is still credited exactly once per UTC day.
- **Money-moving operations are atomic.** Profit crediting, principal refunds and referral payouts all run inside `prisma.$transaction`, so a partial failure never leaves a wallet and its ledger out of sync.

At a glance: **18 Prisma models**, **90+ API route handlers**, **40+ pages**, **16 admin modules**, **6 payment methods**.

---

## Features

### User

| | |
|---|---|
| **Auth** | Email/password signup and login, JWT sessions in HTTP-only cookies, bcrypt password hashing, forgot/reset password over email with expiring tokens |
| **Packages** | Browse investment packages by category, with duration, daily return, risk percentage and time-limited discounts |
| **Deposits** | 6 payment methods — JazzCash, EasyPaisa, NayaPay, SadaPay, Binance and bank transfer — with proof-of-payment image upload and TID/reference tracking |
| **Investments** | Invest from wallet balance or via manual payment; each investment tracks start/end dates, daily return and maturity status |
| **Wallet** | Separate `balance`, `availableBalance` and `lockedBalance` tracking, plus a running daily-profit figure |
| **Referrals** | Unique 5–6 character referral code per user, 5% bonus on referred users' daily returns, per-investment earning attribution and a claim flow |
| **Withdrawals** | Request withdrawal to bank or crypto, with account details capture and admin approval before payout |
| **Offers** | Time-boxed offer schemes with entry amounts and limited slots (`totalSlots` / `filledSlots`) |
| **Transactions** | Full transaction history with status filtering and email verification codes on sensitive operations |
| **Support** | Ticket submission with image attachments, priority levels and threaded admin replies |
| **Reviews** | Submit star ratings and comments, subject to admin moderation |

### Admin

A dedicated back office at `/admin` with 16 management modules:

`dashboard` · `users` · `packages` · `categories` · `investments` · `deposits` · `withdrawals` · `transactions` · `manual-payments` · `payment-details` · `referrals` · `profit-distribution` · `profit-disposed` · `offers` · `reviews` · `support` · `crypto-prices`

Key admin capabilities:

- **Approval queues** for investments, deposits, manual payments and withdrawals, each with a rejection-reason flow
- **Profit distribution** — trigger daily profit runs and dispose of accumulated profit
- **Bulk reward distribution** and manual wallet adjustments, both fully ledgered
- **Analytics dashboard** built with Recharts, plus **XLSX export** of investment data
- **User management** — suspend/activate accounts, delete users, inspect per-user activity
- **Content management** for dashboard banners, info cards, offer banners and crypto price listings

---

## Tech stack

| Layer | Technologies |
|---|---|
| **Framework** | Next.js 16 (App Router, Server Components, Route Handlers), React 19 |
| **Language** | TypeScript 5 |
| **Database** | PostgreSQL with Prisma ORM 5.15 |
| **Auth** | JWT (`jose`, `jsonwebtoken`), `bcryptjs`, Next.js middleware for route protection, role-based access control |
| **Styling** | Tailwind CSS 4, Radix UI primitives, shadcn/ui, `next-themes` for dark mode |
| **Forms** | React Hook Form with Zod schema validation |
| **Media** | Cloudinary, `react-dropzone`, `file-type` for server-side MIME validation |
| **Email** | Nodemailer — password resets and transaction verification codes |
| **Jobs** | `node-cron` for scheduled daily profit distribution |
| **Data viz** | Recharts |
| **Exports** | `xlsx` (SheetJS) |
| **UX** | Sonner toasts, Embla carousel, Vaul drawers, `cmdk` command palette, `input-otp` |

---

## How the profit engine works

The heart of the platform is [`lib/cron/cron.ts`](lib/cron/cron.ts) — the job that credits daily returns across every active investment.

```
For each ACTIVE investment, inside a DB transaction:

  ├─ Re-read the investment inside the transaction
  │     (guards against status changing between fetch and write)
  │
  ├─ Has it matured?  (todayUTC > endDate)
  │     ├─ Credit the final day's profit, if not already credited today
  │     ├─ Refund the principal to the wallet + write an ADMIN_ADJUST ledger row
  │     └─ Mark the investment COMPLETED
  │
  ├─ Already credited today?  (lastProfitDate == todayUTC)
  │     └─ Skip — this is what makes the job idempotent
  │
  └─ Otherwise:
        ├─ Credit dailyReturn to wallet + write a PROFIT ledger row
        ├─ Stamp lastProfitDate = todayUTC
        └─ If the user was referred, credit the referrer 5% of the
           daily return + write a ReferralEarning and a REFERRAL_BONUS row
```

Three details worth calling out:

**Idempotency via UTC date normalisation.** Timestamps are normalised to `Date.UTC(y, m, d)` before comparison, so "has this been paid today?" is a date question, not a timestamp question. Server timezone drift and DST cannot cause a double payout or a skipped day.

**Per-investment error isolation.** Each investment is processed in its own `try/catch` inside its own transaction. One bad row logs and is skipped; the remaining investments still get paid. A single failure never halts the whole run.

**Referral bonuses are deduplicated.** [`lib/referral.ts`](lib/referral.ts) checks for an existing `ReferralEarning` on the same `(referrer, referred user, source investment)` triple before crediting, so a retry cannot double-pay a referrer.

Because the job is idempotent by construction, it's scheduled aggressively (`* * * * *` in [`script/index.ts`](script/index.ts)) rather than depending on a single daily trigger firing successfully.

---

## Data model

18 Prisma models. The core money-flow entities:

```
User ──┬── Wallet            (balance / available / locked)
       ├── Investment ───── Package ──── PackageCategory
       ├── Transaction       (7 types, 4 statuses)
       ├── Deposit           (6 payment methods, proof image, admin approval)
       ├── Withdrawal        (bank or crypto, admin approval)
       ├── ReferralEarning   (referrer ↔ referred, attributed to an investment)
       ├── OfferParticipation ── OfferScheme
       ├── SupportTicket     (status + priority + admin reply)
       └── Review            (moderated)
```

Supporting models: `DashboardContent`, `AdminPaymentDetails`, `InfoCard`, `CryptoPrice`, `OfferContent`.

Enums encode the state machines: `Role`, `Status`, `InvestmentStatus`, `TransactionType`, `TransactionStatus`, `WithdrawalStatus`, `DepositStatus`, `PaymentMethod`, `ReviewStatus`, `SupportTicketStatus`, `SupportTicketPriority`, `ParticipationStatus`.

See [`prisma/schema.prisma`](prisma/schema.prisma) for the full schema.

---

## Project structure

```
risex/
├── app/
│   ├── admin/              # Admin back office — 16 modules
│   ├── api/                # 90+ route handlers
│   │   ├── admin/          # Admin-only endpoints
│   │   ├── auth/           # Signup, login, logout, password reset
│   │   ├── investments/    # Create, wallet purchase, manual payment
│   │   ├── offers/         # Schemes, banners, participation
│   │   ├── user/           # Profile, stats, transactions, referrals
│   │   └── wallet/         # Deposit, withdraw
│   ├── dashboard/          # Authenticated user area
│   └── (public pages)      # Landing, login, signup, FAQ, terms, contact
├── lib/
│   ├── cron/cron.ts        # Daily profit distribution engine
│   ├── referral.ts         # Referral code generation + bonus payout
│   ├── auth.ts, jwt.ts     # Session and token handling
│   ├── email.ts            # Nodemailer transport
│   ├── exchange-rate.ts    # Currency conversion
│   └── prisma.ts           # Prisma client singleton
├── prisma/schema.prisma    # 18 models
├── script/                 # Standalone cron runner + DB seeders
└── middleware.ts           # Route protection + role gating
```

---

## Getting started

### Prerequisites

- Node.js 20+
- PostgreSQL 14+
- pnpm (the repo uses a pnpm lockfile)

### Setup

```bash
# 1. Clone and install
git clone https://github.com/<your-username>/risex.git
cd risex
pnpm install

# 2. Configure environment
cp .env.example .env
# fill in the values — see the table below

# 3. Set up the database
pnpm prisma:generate
pnpm prisma:migrate

# 4. Seed reference data (optional)
pnpm tsx script/seed-categories.ts
pnpm tsx script/seed-dashboard.ts

# 5. Run
pnpm dev
```

The app runs at [http://localhost:3000](http://localhost:3000).

### Running the profit cron

The scheduler runs as a separate process from the web app:

```bash
pnpm script:build
pnpm script:run
```

---

## Environment variables

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `JWT_SECRET` | Signing secret for session tokens |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary account name |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |
| `SMTP_USER` | Mail account username (sender address) |
| `SMTP_PASS` | Mail account password |
| `NEXT_PUBLIC_APP_URL` | Base URL, used in password-reset links |
| `BINANCE_WALLET_ADDRESS` | Deposit address shown for Binance payments |

> Never commit `.env`. Use a fresh `JWT_SECRET` per environment.

---

## Scripts

| Command | Description |
|---|---|
| `pnpm dev` | Start the dev server |
| `pnpm build` | Generate the Prisma client and build for production |
| `pnpm start` | Serve the production build |
| `pnpm lint` | Run ESLint |
| `pnpm prisma:generate` | Regenerate the Prisma client |
| `pnpm prisma:migrate` | Create and apply a migration |
| `pnpm script:build` | Bundle the standalone cron runner with tsup |
| `pnpm script:run` | Start the cron runner |

---

## Deployment

The web app deploys to Vercel with no extra configuration — `pnpm build` runs `prisma generate` before `next build`.

The cron runner is a long-lived Node process and does **not** belong on Vercel's serverless runtime. Either run it on a small always-on host (Railway, Render, Fly.io, a VPS), or replace `node-cron` with a Vercel Cron job that hits a protected route handler calling `processDailyInvestmentProfits()`. The function is idempotent, so either approach is safe.

---

<sub>Built by <a href="https://linkedin.com/in/sharjeel-ur-rehman-dev">Sharjeel Ur Rehman</a> · <a href="https://github.com/maksof-sharjeel">GitHub</a></sub>




Live Project – RISEx:
https://risex-dev-ten.vercel.app/

Demo Credentials:

User Portal
Email: sharjeelpc1999@gmail.com
Password: sharjeelpc1999@

Admin Portal
Email: admin123@gmail.com
Password: admin123@