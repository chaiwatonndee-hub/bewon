# Quote Web App Starter (Next.js + Supabase + Resend)

Minimal MVP for creating quotes, generating PDFs, and emailing them to customers.

## 1) What you need
- Supabase project (Postgres + Storage)
- Resend account (email API)
- Vercel (deploy) or run locally with Node 18+

## 2) Supabase setup
Run this SQL in Supabase SQL editor:

```sql
-- Enable required extensions
create extension if not exists pgcrypto;
create extension if not exists uuid-ossp;

-- Products table
create table if not exists products (
  id uuid primary key default gen_random_uuid(),
  code text unique not null,
  name text not null,
  unit text default 'ชิ้น',
  price numeric(12,2) not null default 0
);

-- Quotes (header)
create table if not exists quotes (
  id uuid primary key default gen_random_uuid(),
  quote_no text unique not null,
  customer_name text not null,
  customer_email text,
  discount_pct numeric(5,2) not null default 0,
  vat_pct numeric(5,2) not null default 7,
  note text,
  sales_name text,
  created_at timestamp with time zone default now()
);

-- Quote items (lines)
create table if not exists quote_items (
  id uuid primary key default gen_random_uuid(),
  quote_id uuid references quotes(id) on delete cascade,
  code text,
  name text not null,
  unit text default 'ชิ้น',
  price numeric(12,2) not null default 0,
  qty numeric(12,2) not null default 1
);
```

Create a Storage bucket named `quotes` (public access is OK for MVP).

## 3) Environment variables (.env.local or Vercel Project Settings)
```
PASSCODE=change-me
SUPABASE_URL=https://YOUR-PROJECT.supabase.co
SUPABASE_SERVICE_ROLE_KEY=YOUR_SERVICE_ROLE_KEY
RESEND_API_KEY=YOUR_RESEND_API_KEY
EMAIL_FROM="Sales <sales@yourdomain.com>"
COMPANY_NAME=Your Company Co., Ltd.
COMPANY_ADDRESS=123 Example Rd, Bangkok
COMPANY_TAX_ID=0105559999999
```

## 4) Run locally
```
npm install
npm run dev
```

## 5) Deploy
- Push this repo to GitHub.
- Import to Vercel.
- Fill environment variables.
- Deploy.
```

