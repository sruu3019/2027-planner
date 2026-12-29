# 2027 Adventure World — Anime 3D Life Planner

An original, gender-neutral, anime-inspired **3D life simulation and personal productivity web app** built with React, Vite, TypeScript, Tailwind CSS, Three.js / React Three Fiber, Recharts, and Supabase.

> **Your life. Your goals. Your journey.**

---

## Features

- **3D Floating Archipelago (`/` & `/app`)** — Interactive cel-shaded floating islands with dynamic Dawn, Day, Sunset, and Night atmospheric lighting, drifting clouds, stars, particles, glowing island beacons, and a **Cozy 2D Fallback** mode for lower-end devices.
- **Customizable 3D Anime Avatar (`/avatar-create` & `/app/avatar`)** — Male, female, or neutral frame, 6 hairstyles, hair/skin/eye/outfit colors, 5 outfits, 6 accessories, and 5 orbiting spirit companions.
- **Email/Password Authentication (`/signup`, `/login`)** — Supabase Auth integration with Row Level Security (RLS) so every user's data is strictly private.
- **One-Time 5-Step Onboarding (`/onboarding`)** — 2027 vision & life priorities, starter goals, build/stop habits, daily routine, and adventure summary.
- **Full CRUD Productivity Modules** (with delete confirmation dialogs):
  - **Goals & Quests (`/app/goals`)** — 10 life categories, progress sliders, island filters, XP rewards.
  - **Habit Tracker (`/app/habits`)** — Build or stop habits, daily/weekly/custom targets, 7-day grid, undo support, streaks.
  - **Daily Missions (`/app/tasks`)** — Priorities, due dates, filters, completion/undo, XP rewards.
  - **Unified Calendar (`/app/calendar`)** — Month and Week views combining goals, missions, events, and Creator Studio posts.
  - **Creator Studio (`/app/creator`)** — Plan Instagram, X (Twitter), and YouTube content with a 5-stage pipeline (`Idea → Planning → Drafting → Ready to Publish → Published`), weekly posting goals, per-platform targets, reference links, and XP bonuses *(planning & tracking only—no auto-publishing)*.
  - **Journal Garden (`/app/journal`)** — Peaceful Japanese-inspired reflection space with mood tracking, gratitude notes, and date filtering.
  - **Progress & XP (`/app/progress`)** — Recharts analytics (7-day XP history, category progress) and an 8-badge Achievements Gallery.
  - **Settings (`/app/settings`)** — Profile & routine editing, avatar shortcut, password change, logout, account deletion, theme (`Light` / `Dark` / `Auto`), sky mood, and 3D performance toggle.

---

## Tech Stack

- **Frontend:** React 19, Vite 6, TypeScript, Tailwind CSS v4, React Router v7, Zustand, Lucide React
- **3D Graphics:** Three.js, React Three Fiber, Drei
- **Charts:** Recharts
- **Backend & Auth:** Supabase (`@supabase/supabase-js`, PostgreSQL with Row Level Security)
- **Hosting:** Vercel (free Hobby tier)

---

## Local Setup

### 1. Install dependencies
```bash
npm install
```

### 2. Configure Supabase
1. Create a free project at [supabase.com](https://supabase.com).
2. Open **SQL Editor → New query** and run the full contents of [`supabase/migrations/0001_initial_schema.sql`](supabase/migrations/0001_initial_schema.sql).
3. Copy `.env.example` to `.env.local` and fill in your **public** project credentials:
   ```env
   VITE_SUPABASE_URL=https://your-project.supabase.co
   VITE_SUPABASE_PUBLISHABLE_KEY=sb_publishable_your_key_here
   ```
   > **Security:** Never commit `.env` or `.env.local`, and never put a `service_role` secret key or database password in frontend code.

### 3. Run locally
```bash
npm run dev
```
Open `http://localhost:5173`.

### 4. Production build
```bash
npm run typecheck
npm run build
```

---

## Deploying to Vercel

1. Push this repository to GitHub (confirm `.env.local` is **not** committed).
2. Log in to [vercel.com](https://vercel.com) → **Add New → Project** → import your GitHub repository.
3. Keep the default Vite settings:
   - **Framework Preset:** `Vite`
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`
4. Add your environment variables under **Project Settings → Environment Variables**:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_PUBLISHABLE_KEY`
5. Click **Deploy**.

This repository includes [`vercel.json`](vercel.json) with a catch-all SPA rewrite so refreshing routes like `/app/goals` or `/login` works cleanly without 404 errors.

---

## Documentation

Full planning documents live in [`docs/`](docs/):
- `01-PRD.md` — Product Requirements Document
- `02-ARCHITECTURE.md` — System Architecture
- `03-DATABASE.md` — Database Schema & RLS Overview
- `04-ROADMAP.md` — 10-Phase Roadmap
- `05-FOLDER-STRUCTURE.md` — Folder Map
- `06-TECH-EXPLAINED.md` — Beginner-Friendly Tech Guide
