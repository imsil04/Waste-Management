# SaafLoop — Saaf Karachi Smart Waste Loop

**SaafLoop** is a full-stack civic waste-management prototype built for the **Saylani Mass IT "Saaf Karachi" Challenge**. It connects **Citizens**, **Supervisors**, **Drivers**, and **Recyclers** in one live feedback loop powered by Next.js App Router, Prisma (SQLite), Leaflet/OpenStreetMap, Recharts, and `@google/genai` (Gemini vision with clearly labelled Mock AI fallback).

---

## Tech Stack

- **Framework:** Next.js App Router (TypeScript)
- **Styling:** Tailwind CSS v4 (`@tailwindcss/postcss`)
  - Deep green sidebar `#0F3D2E` · Off-white canvas `#F6F7F2` · Lime accent `#B7E44C` · Coral critical highlight `#FF6B5E`
- **Database:** Prisma 6 + SQLite (`prisma/dev.db`)
- **Maps & Charts:** Leaflet + OpenStreetMap, Recharts
- **AI Vision:** `@google/genai` using `GEMINI_API_KEY` and `GEMINI_MODEL` (default `gemini-3.8-flash`, using `ThinkingLevel.LOW` without deprecated `temperature`/`top_p`/`top_k`), with automatic clearly labelled **Mock AI** fallback when no API key is configured.

---

## Quick Start (Windows PowerShell)

1. Install **Node.js LTS** (if not installed):
   ```powershell
   winget install --id OpenJS.NodeJS.LTS -e
   ```
   Restart your terminal and confirm:
   ```powershell
   node -v
   npm -v
   ```

2. Configure environment variables:
   ```powershell
   Copy-Item .env.example .env
   ```
   *(Leave `GEMINI_API_KEY=""` to use the built-in Mock AI fallback, or paste a real key from Google AI Studio.)*

3. Install dependencies, initialize SQLite, and seed 30 Karachi demo cases + 4 drivers + 3 recyclers:
   ```powershell
   npm install
   npm run db:setup
   ```

4. Run the app:
   ```powershell
   npm run dev
   ```
   Open **http://localhost:3000**.

---

## Priority & Cleanliness Formulas

### Case Priority Score
```
severity × 12 + min(reportCount, 5) × 4 + (hazard || nearSensitiveSite ? 10 : 0) + min(hoursOpen / 6, 10)
```

### City Cleanliness Score (0–100)
```
clamp(78 - openRatio × 34 - criticalRatio × 28 + verifiedRatio × 24, 0, 100)
```

---

## API Overview

| Endpoint | Purpose |
| --- | --- |
| `GET /api/dashboard` | KPIs, cleanliness gauge breakdown, waste chart, hotspots, priority queue, live map data |
| `GET /api/cases`, `POST /api/cases` | Filter cases or submit citizen waste report (multipart photo upload supported) |
| `GET /api/cases/[id]`, `PATCH /api/cases/[id]` | View details, assign drivers, override AI, enforce Supervisor-only `Verified` / `Reopened` (**HTTP 403** for other roles) |
| `POST /api/cases/[id]/merge` | Merge a duplicate report within 50 m and recalculate priority score |
| `POST /api/cases/[id]/after-photo` | Driver after-cleanup photo upload + AI before/after comparison |
| `POST /api/cases/[id]/claim` | Recycler batch claim / release |
| `GET /api/drivers`, `POST /api/drivers/[id]/trip` | Driver list and Start/Stop trip state |
| `POST /api/drivers/[id]/location` | Active-trip GPS ping (**HTTP 409** strictly enforced when trip is inactive) |
| `POST /api/ai/analyze`, `POST /api/ai/compare` | Gemini vision (or labelled Mock AI fallback) |
| `POST /api/duplicates` | Haversine 50 m duplicate detector |
| `GET /api/uploads/[filename]` | Safe image serving from `data/uploads/` |

---

## 3-Minute Demo Script

1. **0:00–0:40 — Operations Dashboard (`/`)**: Point out the 4 KPI cards, City Cleanliness Score gauge (hover/click info icon for the formula tooltip), live Karachi Leaflet map refreshing every 10s, Priority Queue, and **Problem → Recommended Action** banner.
2. **0:40–1:20 — Citizen Report & 50 m Duplicate Detection (`/report`)**: Click **Use my current location** (or keep default coordinates near `SL-1001`), click **Analyze with AI** (shows Mock AI / Gemini badge), observe the live **50 m Haversine duplicate alert**, and merge or submit a new case.
3. **1:20–2:00 — Driver Live GPS Console (`/driver`)**: Pick off-duty driver `DRV-04` and click **Send GPS Ping Now** to show the **HTTP 409 guard**, then click **Start Trip** to enable throttled ~10s `watchPosition` tracking.
4. **2:00–2:40 — Verification Slider & Role Guard (`/cases/SL-1004`)**: Drag the interactive **Before / After** slider, run **AI Compare**, switch role to **Driver** and click **Verify Cleanup** to show server-enforced **HTTP 403**, then switch back to **Supervisor** and verify.
5. **2:40–3:00 — Recycler Portal (`/recycler`)**: Filter recyclable Plastic/Organic/Construction/E-Waste batches across Karachi districts and claim/release a lot as **GreenLoop Karachi**, **Indus Plastics Recovery**, or **Korangi EcoSort**.
