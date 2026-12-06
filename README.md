# Zálohomat

**A live map of deposit-return points in Slovakia: find the nearest reverse vending machine that actually works right now.**

Since 2022 Slovakia has a deposit system for PET bottles and cans (*zálohový systém*). Every larger shop takes the empties back, but nobody tells you whether the machine is full, broken, or the shop is already closed. Zálohomat answers exactly that question: it shows the closest return points on a map, estimates whether each machine is working right now, and lets people on the spot confirm or report its state.

🌐 **Live app:** [zalohomat-sooty.vercel.app](https://zalohomat-sooty.vercel.app)
📱 Works in any mobile browser and installs as an app (PWA), no store needed.
🗣️ Interface in Slovak and Russian.

<p align="center">
  <img src="screenshots/home.jpg" width="270" alt="Home screen: nearest working machine and map">
  <img src="screenshots/detail.jpg" width="270" alt="Machine detail card">
  <img src="screenshots/report.jpg" width="270" alt="Report sheet">
</p>

---

## Contents

- [Features](#features)
- [Screens](#screens)
- [How the status works](#how-the-status-works)
- [Anti-abuse and privacy](#anti-abuse-and-privacy)
- [Data sources](#data-sources)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Running locally](#running-locally)
- [Deployment](#deployment)
- [Maintenance](#maintenance)
- [Roadmap](#roadmap)
- [License and attribution](#license-and-attribution)

---

## Features

- **Nearest working machine first.** The home screen picks the best nearby option, weighing distance against how sure we are the machine works, not just the closest pin.
- **Map of all of Slovakia.** Dark map with clustered markers that split into individual shops as you zoom in. Each marker is coloured by status.
- **Honest status.** A machine confirmed by a person on the spot looks different from a machine that is only *presumed* to work because the shop is open. Estimates always carry a percentage and the label *"not confirmed by people"*.
- **Machine card.** Shop name and address, opening hours today, what it accepts (bottles, cans), type of return (automatic, high-capacity, manual at the till, coupon), a 24-hour status timeline, the report feed, and one-tap navigation in Google Maps.
- **One-tap reports.** *Works / Partially / Doesn't work*, plus quick reasons: full, doesn't take cans, doesn't take PET, no receipt, long queue, shop closed, system error. Reports are accepted only within 150 m of the machine.
- **Filters.** By status, by chain (Lidl, Billa, Kaufland, Tesco, Terno, COOP Jednota) and by type (high-capacity machines, cans).
- **Search** across the whole database by shop name, chain, address or city.
- **City picker** for 28 Slovak cities, with automatic selection from geolocation.
- **Brand logos and shop photos** for a recognisable list instead of anonymous pins.
- **Installable PWA** with a standalone window and its own icon.
- **No account.** Users get an anonymous session automatically; no sign-up, no e-mail.

## Screens

> Screenshots of the live app in Bratislava on a phone-sized viewport (390 × 844).

| Home | Map and filters | List and search |
|:---:|:---:|:---:|
| <img src="screenshots/home.jpg" width="250"> | <img src="screenshots/filters.jpg" width="250"> | <img src="screenshots/list.jpg" width="250"> |
| Nearest working machine, mini-map, nearby list | Filter by chain and return type | Search the whole database |

| Machine card | Report | How we know |
|:---:|:---:|:---:|
| <img src="screenshots/detail.jpg" width="250"> | <img src="screenshots/report.jpg" width="250"> | <img src="screenshots/legend.jpg" width="250"> |
| Hours, accepted packaging, 24 h timeline, feed | State and quick reasons; sending needs a location check | Legend: confirmed vs presumed |

| City picker | Info | Russian interface |
|:---:|:---:|:---:|
| <img src="screenshots/city.jpg" width="250"> | <img src="screenshots/info.jpg" width="250"> | <img src="screenshots/home-ru.jpg" width="250"> |
| Choose a city when location is off | Data sources, privacy, licences | One tap switches SK ⇄ RU |

## How the status works

There is no public real-time feed of machine health in Slovakia. Operators (TOMRA, Envipco, …) have telemetry, but only inside their own systems. So Zálohomat derives the status from what *is* available, in this order of priority:

| Source | What it gives | Weight |
|---|---|---|
| Reports from people on the spot | Confirmed status | Highest, overrides everything |
| Shop opening hours (OSM) | Is the shop open right now | Base of the estimate |
| Google Places `business_status` | Temporarily / permanently closed | Lowers or zeroes the estimate |
| Base uptime 93 % | Published average machine availability | Prior probability |

How it plays out (`src/lib/liveness.ts`):

- **Someone reported recently** → show that status, solid colour, no percentage.
- **Shop open, no faults reported** → *"Probably works, 93 %"*, dashed outline, muted colour.
- **Shop closed** → *"Not available now"*.
- **Hours unknown** → assume a typical grocery schedule (Mon–Sat 7–21, Sun 8–20) with lower confidence (70 %).
- **Permanently closed** → effectively removed.

**Consensus, not a single vote.** The machine status is a weighted sum of recent reports with a 3-hour half-life, so old reports fade on their own and one person cannot flip a machine. Each reporter has a reputation: agreeing with the consensus raises their weight, contradicting it lowers it, and systematic liars are shadow-banned.

## Anti-abuse and privacy

| Layer | What it does |
|---|---|
| Client | Never writes to the database. Only calls the app's own `/api/*` routes |
| Route handlers | Zod validation, optional Cloudflare Turnstile, IP hashed with a secret salt |
| `submit_report` RPC | Rejects poor GPS accuracy (> 100 m) and distance > 150 m; rate limit 12 per hour and 1 per machine per 15 min |
| Consensus | Weighted, time-decayed; one vote never decides |
| Reputation | Weight grows or shrinks with agreement; `flag_suspicious_reporters()` shadow-bans outliers |
| RLS | `reports` has no INSERT policy at all; writes go only through a `SECURITY DEFINER` function |
| Headers | CSP, HSTS, `X-Frame-Options: DENY` (in `next.config.mjs`) |

**Privacy:** the raw IP is never stored, and neither is the user's location. When a report is sent, the server only computes and keeps the distance to the machine in metres.

## Data sources

- **OpenStreetMap** — supermarkets, department stores and cash & carry shops of chains that are legally required to run a return point (shops over 300 m²). Points without a real name are dropped; a `quality` column hides anything incomplete.
- **Geocoding** fills in missing street addresses.
- **Google Places** (optional) — business status and shop photos.
- **Users** — the working status of each machine.
- Planned: the official registry of the deposit system administrator (*Správca zálohového systému*).

## Tech stack

| Part | Technology |
|---|---|
| Frontend | Next.js 15 (App Router), React 19, TypeScript |
| Map | Leaflet with CARTO dark tiles |
| Backend | Next.js route handlers on Vercel |
| Database | Supabase: Postgres + PostGIS, RLS, anonymous auth |
| Validation | Zod |
| Scheduling | Vercel Cron (daily) + external cron for 15-minute refreshes |
| Analytics | Vercel Analytics |
| Font | Titillium Web |

## Project structure

```
zalohomat/
├── src/
│   ├── app/
│   │   ├── page.tsx, layout.tsx, manifest.ts, globals.css
│   │   └── api/
│   │       ├── machines/           ← points in view (bbox + clusters), search
│   │       ├── reports/            ← accepts reports: validation, captcha, IP hash
│   │       ├── cron/refresh/       ← status decay + Google Places check
│   │       ├── photo/              ← shop photo proxy
│   │       └── logos/              ← chain logos
│   ├── components/
│   │   ├── AppShell.tsx            ← the whole UI: home, list, detail, info, report sheet
│   │   ├── MapView.tsx             ← Leaflet map with clusters
│   │   ├── CityPicker.tsx
│   │   └── Photo.tsx, icons.tsx
│   └── lib/                        ← status & liveness logic, opening hours, i18n (SK/RU),
│                                     chains, cities, Supabase clients
├── supabase/migrations/            ← schema, consensus, RLS, PostGIS functions (0001–0011)
├── scripts/                        ← data import and maintenance
├── DEPLOY.md, PROD.md, CRON.md     ← detailed guides (Russian)
└── DATA-SOURCES.md, DATA-PLAN.md   ← data research notes (Russian)
```

## Running locally

Requirements: Node.js 20+, a free [Supabase](https://supabase.com) project.

```bash
git clone https://github.com/Sargeist/zalohomat.git
cd zalohomat
npm install
cp .env.example .env.local      # fill in the values below
```

1. In Supabase, run the SQL files from `supabase/migrations/` in order (SQL Editor).
2. Enable **Authentication → Anonymous sign-ins**.
3. Fill `.env.local`:

| Variable | Needed for |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | The app |
| `SUPABASE_SERVICE_ROLE_KEY` | Import scripts and cron only. Never commit it |
| `IP_HASH_SALT` | Hashing reporter IPs |
| `CRON_SECRET` | Protecting `/api/cron/refresh` |
| `NEXT_PUBLIC_TURNSTILE_SITE_KEY`, `TURNSTILE_SECRET_KEY` | Optional captcha on reports |
| `GOOGLE_PLACES_API_KEY` | Optional shop status and photos |

4. Load data and start:

```bash
npm run import:shops   # shops of return-point chains from OpenStreetMap
npm run geocode        # fill in missing street addresses
npm run dev            # http://localhost:3000
```

Other scripts: `import:osm` (points tagged as reverse vending machines), `import:city` (one city), `import:file` (import from a JSON file), `diagnose` (data quality check).

> A report from your desk will fail with `too_far` — that's the 150 m geo-check working. See `DEPLOY.md` for how to relax it during development.

## Deployment

The app is deployed on **Vercel**: import the repo, add the environment variables, deploy. `vercel.json` schedules `/api/cron/refresh` once a day (the Hobby plan limit); for refreshes every 15 minutes use an external scheduler such as cron-job.org with `Authorization: Bearer <CRON_SECRET>`. Full step-by-step guides: [`DEPLOY.md`](DEPLOY.md), [`CRON.md`](CRON.md), [`PROD.md`](PROD.md).

**Install on a phone:** open the site, then *Android/Chrome:* menu → *Install app*; *iOS/Safari:* Share → *Add to Home Screen*.

## Maintenance

- Re-import OpenStreetMap data weekly.
- Run `select flag_suspicious_reporters();` daily (or schedule it with `pg_cron`).
- Main health metric: the share of points that received at least one report.

## Roadmap

- [ ] Official feed from the deposit system administrator
- [ ] Shop staff dashboard: a "broken" mark from the shop gets maximum weight
- [ ] Cloudflare Turnstile widget in the report sheet before public launch
- [ ] Partnership with machine operators for real-time telemetry
- [ ] Native wrapper (Capacitor) for push notifications

## License and attribution

Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors (ODbL) · map tiles © [CARTO](https://carto.com/attributions).
Chain names and logos belong to their respective owners and are used only to identify shops.
