<h1 align="center">Sharjeel Ur Rehman</h1>

<p align="center">
  <b>Full-Stack Developer</b> · Next.js · React · TypeScript · Node.js · PostgreSQL<br>
  Karachi, Pakistan — open to remote
</p>

<p align="center">
  <a href="https://linkedin.com/in/sharjeel-ur-rehman-dev">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
  <a href="mailto:sharjeelpc1999@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email">
  </a>
</p>

---

I build production web applications end to end — database schema through deployed UI.

Three years at Maksof, mostly on **transactional systems where correctness matters**: financial ledgers, scheduled money-moving jobs, role-based access control, and REST APIs other teams depend on.

Most of my work lives in private client repositories, so this page is where I write about what I've actually built.

---

## 🛠 Tech

**Languages**
<br>
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

**Frontend**
<br>
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn/ui-000000?style=flat-square&logo=shadcnui&logoColor=white)
![React Hook Form](https://img.shields.io/badge/React_Hook_Form-EC5990?style=flat-square&logo=reacthookform&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white)

**Backend**
<br>
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)

**Tools & Services**
<br>
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Pusher](https://img.shields.io/badge/Pusher-300D4F?style=flat-square&logo=pusher&logoColor=white)
![SendGrid](https://img.shields.io/badge/SendGrid-51A9E3?style=flat-square&logo=sendgrid&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud_Storage-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=flat-square&logo=cloudinary&logoColor=white)

---

## 📦 What I've built

### RiseX — Investment Platform

**[Live demo →](https://risex-dev-ten.vercel.app)**

`Next.js 16` `React 19` `TypeScript` `Prisma` `PostgreSQL` `Tailwind CSS`

A full investment product covering the complete money lifecycle: package browsing, deposits with proof-of-payment verification, automated daily profit distribution, referral payouts, and withdrawals with admin approval.

**Scale:** 18 data models · 90+ API route handlers · 40+ pages · 16 admin modules · 6 payment integrations

<details>
<summary><b>The interesting part: making a money-moving cron job safe to re-run</b></summary>

<br>

The core of the platform is a scheduled job that credits daily returns to every active investment. Anything that moves money on a timer has to survive being retried, running twice, or dying halfway through. Three things make that work:

**Idempotency through UTC date normalisation.** Every investment carries a `lastProfitDate`. Before crediting, both that date and today are normalised to `Date.UTC(y, m, d)` — so "has this been paid today?" becomes a date comparison, not a timestamp comparison. Server timezone drift and DST transitions can't cause a double payout or a skipped day. The job is safe enough to schedule every minute rather than betting everything on one daily trigger firing successfully.

**Atomicity per investment.** Each investment is processed inside its own database transaction, and the investment row is re-read *inside* that transaction before any write — so a status change between fetch and write can't be clobbered. Wallet credit, ledger row, and status update either all land or none do.

**Failure isolation.** Each investment gets its own `try/catch`. One bad row logs and is skipped; every other investment still gets paid. A single failure never halts the run.

Beyond the job itself, no wallet balance is ever mutated without a matching ledger row across 7 transaction types, and referral bonuses are deduplicated on the `(referrer, referred user, source investment)` triple so a retry can't double-pay.

</details>

<br>

### Pharmaceutical Supply Chain & Purchase Order System

`Next.js` `TypeScript` `Prisma` `PostgreSQL` `REST APIs`

An end-to-end supply chain platform delivering **23+ core modules** — purchase order management, logistics tracking, automated reporting, and role-based workflows with real-time updates.

<details>
<summary><b>What the work involved</b></summary>

<br>

Relational schema design for high-frequency transactional data, RBAC across multiple user types with different visibility into the same records, automated report generation, and real-time status propagation so warehouse, logistics and procurement views stay in sync without manual refresh.

</details>

---

## 💼 Experience

**Full Stack Engineer** · Maksof · *Sep 2023 – Present*
<br>
Building full-stack applications with Next.js, React, TypeScript, Node.js and NestJS. Relational schema design and complex queries in PostgreSQL via Prisma. REST APIs, scheduled jobs, and RBAC authentication. Third-party integrations including Pusher, SendGrid and Google Cloud Storage. Code reviews, production debugging, and front-end performance work.

**Frontend Developer Intern** · Plural Dynamics *(remote)* · *2023*
<br>
Responsive, reusable UI components in React with MUI, Ant Design and Tailwind. Figma to production-ready interfaces, REST API integration, and cross-browser bug fixes on Git-based workflows.

**BS Computer Science** · Federal Urdu University · *2019 – 2023* · CGPA 3.2 / 4.0

---

## 📫 Reach me

I'm open to **work full-stack roles**. Based in PKT (UTC+5) — I overlap with European hours and US-East mornings.

- **LinkedIn** — [sharjeel-ur-rehman-dev](https://linkedin.com/in/sharjeel-ur-rehman-dev)
- **Email** — sharjeelpc1999@gmail.com

<sub>Most of my production work lives in private client repositories. Happy to walk through architecture, schema design, or specific implementation decisions in a conversation.</sub>





Live Project – RISEx:
https://risex-dev-ten.vercel.app/

Demo Credentials:

User Portal
Email: sharjeelpc1999@gmail.com
Password: sharjeelpc1999@

Admin Portal
Email: admin123@gmail.com
Password: admin123@