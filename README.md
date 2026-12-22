# EventHub — College Event Registration & Ticketing Platform

A responsive web application for browsing college events, registering participants, simulating checkout, and generating downloadable PDF tickets with QR-style layouts.

**Links:** [Live Demo](https://event-hub-eight-tau.vercel.app) · [Source Code](https://github.com/hemu1196/eventHub)

---

## Overview

EventHub streamlines event discovery, registration, and ticket issuance for campus festivals, hackathons, and workshops. It works out of the box in offline Demo Mode (curated mock events + `localStorage` persistence) and optionally connects to Supabase PostgreSQL when environment variables are supplied.

## Core Features

**Implemented**
- **Event catalog & filtering:** Debounced search, category filters, and grid/list views.
- **Dual mode:** Runs automatically with mock data when no Supabase credentials are set, or syncs with Supabase tables when configured.
- **Registration & PDF tickets:** Client-side branded PDF ticket download using `jsPDF` and `html2canvas` with generated registration IDs (`REG-2026-XXXX`).
- **Simulated payment flow:** Interactive checkout state simulation (`EventDetailPage.jsx`). *Note: No live Razorpay SDK or payment gateway backend is integrated.*
- **Admin dashboard (`/admin`):** Event CRUD, summary metrics, and participant tracking with `localStorage` fallback sync.
- **Vercel SPA routing:** Configured via `vercel.json`.

**Planned**
- Replace client-side admin password gate with Supabase Auth and server-enforced RLS policies.
- Integrate a real payment gateway test-mode SDK (e.g., Razorpay/Stripe) with webhook verification if live payments are needed.
- Add automated component tests and a GitHub Actions build workflow.

## Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | React 19, React Router v7, Tailwind CSS v4, Vite 8 | Responsive SPA and UI styling |
| Tickets | `jsPDF`, `html2canvas` | Client-side PDF ticket export |
| Database (Optional) | Supabase (`@supabase/supabase-js`) | PostgreSQL event & registration persistence |
| Deployment | Vercel | Static hosting and SPA rewrites |

## Screenshot

![EventHub live web interface](docs/screenshots/eventhub-live.png)
*Live app deployed on Vercel (`event-hub-eight-tau.vercel.app`).*

## Getting Started

### Demo Mode (Default)
```bash
git clone https://github.com/hemu1196/eventHub.git
cd eventHub
npm install
npm run dev
```
Open `http://localhost:5173`.

### Optional Supabase Mode
1. Create a Supabase project and execute `schema.sql` in the SQL Editor.
2. Copy `.env.example` to `.env` and populate:
   ```env
   VITE_SUPABASE_URL=https://your-project-id.supabase.co
   VITE_SUPABASE_ANON_KEY=your-anon-key-here
   ```
3. Restart `npm run dev`.

### Build & Lint
```bash
npm run build
npm run lint
```

## Security Notes & Limitations

- **Client-side admin demo gate:** `/admin` uses a hardcoded demo password (`admin123`) checked in `src/pages/AdminPage.jsx`. This is intended solely for local/classroom demos and is not suitable for securing real event data.
- **Simulated payments:** Checkout states simulate Razorpay-style payment flow in frontend state; no real transactions occur.
- **No automated tests or CI workflow** are currently configured.

## Author

**Hemachandra Pinjala** ([@hemu1196](https://github.com/hemu1196))

## License

No license file is currently included in this repository. All rights remain reserved by the author unless a license is explicitly added.
