# Tradehub

A full-stack **vendor marketplace** — buyers browse products from verified vendors, and payments are held in **escrow** until the deal completes. Built with Next.js (App Router) and a Postgres/Supabase backend secured end to end with row-level security.

## What it does

- **Vendor onboarding & verification** — vendors sign up, register business details, and list products under their own account.
- **Product catalog** — browse and search products by category; each product belongs to a verified vendor.
- **Escrow-protected payments** — funds are held and released through a server-side Postgres function, so neither side is exposed to the other's risk.
- **Accounts & auth** — email/phone authentication wired through Supabase, with profile and vendor dashboards.
- **Notifications** — multi-channel notification plumbing for order and account events.
- **Internationalized** — multi-language UI (i18n).

## Engineering highlights

- **Security by default:** every table is protected with **Row-Level Security** — dedicated migrations wire up auth, enforce per-vendor data isolation, and gate access. A buyer can never read or write another vendor's data.
- **Escrow as a database RPC:** the payment flow is a single, auditable Postgres function (`escrow_payment_rpc`) rather than scattered client logic — the money path lives in one place, inside a transaction.
- **Server-side auth:** uses `@supabase/ssr` so sessions are validated on the server, not trusted from the client.
- **Versioned schema:** the entire backend — schema, RLS, auth triggers, seed data, business rules — is captured in ordered SQL migrations, so the database is reproducible from scratch.

## Stack

**Frontend** · Next.js 15 (App Router) · React · TypeScript · Tailwind CSS · shadcn/ui · Base UI
**Backend** · Supabase (Postgres, Auth, RLS) · SQL migrations · server-side rendering

## Run it locally

```bash
npm install
# add your Supabase keys to .env.local (NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_ANON_KEY)
npm run dev
```

Apply the database with the Supabase CLI:

```bash
supabase start
supabase db reset   # runs every migration in supabase/migrations
```

Then open [http://localhost:3000](http://localhost:3000).

## Project layout

| Path | Contents |
|---|---|
| `src/app` | App Router pages — vendors, products, account, auth, API routes |
| `src/components` | UI components (shadcn/ui based) |
| `src/lib` | Supabase clients, i18n, data helpers |
| `supabase/migrations` | Ordered SQL: schema, RLS, auth wiring, escrow RPC, notifications, seed |
