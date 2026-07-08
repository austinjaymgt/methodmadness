# Madness Method

Event-ops command center — one screen replacing the market calendar / CX deck /
Aramark order / AV order split described in the PRD.

## Setup

```bash
npm install
cp .env.example .env
```

Fill in `.env`:
- `VITE_SUPABASE_URL` / `VITE_SUPABASE_ANON_KEY` — from your Supabase project settings
- `VITE_APP_PASSWORD` — whatever single-user password you want to gate the app with

Run `madness_method_schema.sql` (from the data model doc) against your Supabase
project's SQL editor before starting the app — the queries in `src/lib/queries.js`
expect the `market_cycles` table and `open_items` view to already exist.

```bash
npm run dev
```

## What's actually built

- **Open Items** (`/`) — fully wired to the live `open_items` view, filterable
  by workstream, sortable by urgency or workstream.
- Cycle switcher in the sidebar — pulls real rows from `market_cycles`,
  reloads Open Items when you switch.
- Password gate — single-user, per the schema's auth decision. Session-only
  (clears on browser close), not real auth — upgrade to Supabase Auth if a
  second user ever needs in.
- Everything else in the sidebar (Run of Show, Vendors, Budget, Floral,
  Furniture, Product Displays, Checklist) is a **stubbed route only** —
  the nav works, the pages don't have real content yet.

## Stack

React + Vite + Tailwind v4 + Supabase JS client + React Router.
# methodmadness
