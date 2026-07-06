# Vaishnavi Jewellers — Accounting

A small internal web app for tracking accounts at Vaishnavi Jewellers: partner
capital (KGR & KCR), purchases from gold/silver sellers, sales to customers,
manufacturing jobs, and gold loans (lending against pledged gold).

## Stack

Next.js (App Router, TypeScript) + Tailwind CSS + Prisma + PostgreSQL +
NextAuth (credentials login).

## Local development

**Prerequisites:** Node.js 20+, Docker (for local Postgres).

```bash
npm install

# start a local Postgres in Docker
docker compose up -d

# create the database schema
npx prisma migrate dev

# seed the two partner logins (kgr / kcr)
npx prisma db seed

# run the app
npm run dev
```

Open http://localhost:3000. Default logins (**change these before real use** —
edit them via a direct DB update or re-seed with different values):

| Username | Password      | Partner |
|----------|---------------|---------|
| `kgr`    | `changeme123` | KGR     |
| `kcr`    | `changeme123` | KCR     |

### What's in each section

- **Dashboard** — capital/purchases/sales/active-loan totals, plus a day-wise
  summary table with a date-range filter.
- **Partners** — KGR's and KCR's capital ledgers (deposits/withdrawals) with a
  running balance.
- **Purchases** — add sellers (Gold or Silver), click into a seller to record
  purchases from them, plus a rollup summary across all sellers.
- **Customers** — add customers, click into one to record sales to them.
- **Manufacturers** — add manufacturers, track jobs given (raw metal handed
  over) and received (finished ornaments), with wastage shown once a job is
  marked received.
- **Gold Loans** — loans given against pledged gold: date given, person,
  item, weight, purity, loan amount, interest rate, and (once released)
  release date + interest received. Estimated interest accrued-to-date is
  computed live for anything still active.

Example: recording a purchase from a seller — go to Purchases → add a seller
(e.g. "Ramesh Gold Traders", metal: Gold) → click into that seller → fill in
date, item, purity, weight, and rate per gram (the total auto-calculates from
weight × rate if you leave Total blank).

## Deploying for free (Vercel + Neon)

This app can run for free using [Vercel](https://vercel.com) (hosting) and
[Neon](https://neon.tech) (serverless Postgres, free tier).

1. **Push this project to your own GitHub repo** (it isn't hosted anywhere
   yet — `git init` has already been run locally with one commit; create an
   empty repo on your GitHub account and push):
   ```bash
   git remote add origin <your-repo-url>
   git push -u origin main
   ```
2. **Create a free Neon project** at https://neon.tech → new project → copy
   the connection string it gives you (starts with `postgresql://...`).
3. **Create a Vercel project**: go to https://vercel.com/new, import the
   GitHub repo you just pushed.
4. **Set environment variables** in the Vercel project's Settings →
   Environment Variables:
   - `DATABASE_URL` = the Neon connection string from step 2
   - `NEXTAUTH_SECRET` = any long random string (generate one with
     `openssl rand -base64 32`)
   - `NEXTAUTH_URL` = your Vercel deployment URL (e.g.
     `https://vaishnavi-jewellers.vercel.app`) — you can set this after the
     first deploy once you know the URL
5. **Run migrations against Neon** once, from your machine, pointing at the
   Neon `DATABASE_URL` (e.g. put it temporarily in `.env` or prefix the
   command):
   ```bash
   DATABASE_URL="<neon-connection-string>" npx prisma migrate deploy
   DATABASE_URL="<neon-connection-string>" npx prisma db seed
   ```
6. **Deploy** — Vercel deploys automatically on push to the connected branch.
   After the first deploy, go back and set `NEXTAUTH_URL` to the real
   deployment URL if you didn't already, then redeploy.

After that, both partners can log in from any device at the Vercel URL, and
data persists in Neon.

## Project structure

```
prisma/schema.prisma       data model (partners, sellers, purchases, customers,
                            sales, manufacturers, manufacturing jobs, gold loans)
prisma/seed.ts              seeds the kgr / kcr logins
src/auth.ts, auth.config.ts NextAuth credentials login (edge-safe split config)
src/middleware.ts           redirects unauthenticated requests to /login
src/app/(dashboard)/        all protected pages (dashboard, partners, purchases,
                            customers, manufacturers, gold-loans) sharing one
                            nav layout
src/app/actions/            server actions used by each page's forms (add/edit)
src/lib/                    prisma client, formatting helpers, gold-loan interest math
```
