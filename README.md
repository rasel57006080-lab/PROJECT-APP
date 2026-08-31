# CAD Operator App

A dark, professional CAD/engineering web app for a Civil & Architectural CAD
Draftsman — built with **Next.js 14 (App Router) + TypeScript + Tailwind CSS**,
ready to deploy on **Vercel**.

## Features

1. **Dashboard** — Total projects, completed drawings, pending work, recent projects, drawing status breakdown.
2. **CAD Drawing** — In-browser 2D sketch tool (line / rectangle / circle / freehand) with grid snapping, live dimension labels, undo/redo, and PNG export.
3. **Drawing Management** — Track drawings by project, client, type, number, revision, and status. Upload DWG/PDF/Image (stored locally in the browser).
4. **BOQ (Bill of Quantities)** — Editable item table with units, rates, auto amounts, VAT/contingency, grand total, and CSV export.
5. **CAD Tools** — Length, Area, Concrete Volume (with mix ratios & cement bags), Rebar Weight, Column/Beam/Slab, Pile Cap, and Drawing Scale Converter.
6. **AI CAD Assistant** — Chat interface with optional image upload; plug in any OpenAI-compatible API key (model + endpoint configurable).
7. **Portfolio** — Gallery of completed CAD projects (floor plans, elevations, sections, structural, 3D).
8. **Contact / Hire Me** — WhatsApp, Email, Phone, Facebook, LinkedIn with a "Hire Me" button.

## Tech Stack

- Next.js 14 (App Router)
- TypeScript
- Tailwind CSS
- lucide-react (icons)
- Browser `localStorage` for persistence (no database required)

## Getting Started

```bash
npm install
npm run dev
# open http://localhost:3000
```

## Deploy to Vercel

**Option A — Vercel CLI**

```bash
npm i -g vercel
vercel        # preview
vercel --prod # production
```

**Option B — GitHub + Vercel (recommended)**

1. Push this folder to a GitHub repository.
2. Go to [vercel.com/new](https://vercel.com/new) and import the repo.
3. Vercel auto-detects Next.js — no extra configuration needed. Click **Deploy**.

No environment variables are required. All data is stored in the user's browser.

## AI Assistant Setup

1. Open the app → **AI Assistant** → **Settings**.
2. Enter an OpenAI-compatible endpoint (default `https://api.openai.com/v1`), your API key, and model (e.g. `gpt-4o-mini`).
3. The key is stored only in your browser and never leaves your machine except to your configured endpoint.

## Customizing Contact Info

Edit `app/contact/page.tsx` (the `PROFILE` object) to set your name, email,
WhatsApp number, phone, and social links.
