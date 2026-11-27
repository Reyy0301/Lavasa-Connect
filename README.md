# Lavasa Connect

A mobile-first college showcase for Christ University, Lavasa. Visitors can browse a sample directory, report a civic issue, and follow private updates. Staff can triage, assign, answer, resolve, simulate forwarding, and publish expiring travel notices.

## Run from a terminal

Install **Node.js 24 or newer** from [Node.js](https://nodejs.org/en/download). npm comes with it. Extract the ZIP. Open a terminal in the extracted folder that contains `package.json`.

```sh
node --version
npm ci
cp .env.example .env
npm run seed
npm run dev
```

On Windows PowerShell, replace the `cp` line with `Copy-Item .env.example .env`. Open [http://localhost:3000](http://localhost:3000). Press **Ctrl+C** in the terminal to stop the app.

The seed command creates a staff account and inserts the sample overdue streetlight report `LC-DEMO-OVERDUE`. It updates the selected demo user's password on repeat runs and preserves previously submitted reports. Open **Staff dashboard** in the footer and enter **demo** / **LavasaDemo2026!**, or edit both values in `.env` and run the seed command again. Use fake report details and photos during the showcase. The seed password is a public demo value.

SQLite creates `data/lavasa.sqlite` on first run. Keep that folder to retain reports between restarts. A fresh demo can use a different `DATABASE_PATH`, followed by the seed command. Keep the database and its WAL files private. Stop the app before making a file copy for backup.

Optional development shortcut: set `NEXT_PUBLIC_LOCAL_DEMO_LOGIN=1` and restart the dev server. **Enter local demo** is restricted to development on a loopback hostname, requires a seeded staff account, and is disabled in production builds. Leave it off when operating outside your own development machine.

### Production build and type checks

Stop the dev server first.

```sh
npm run build
npm run check
npm start
```

Open [http://localhost:3000](http://localhost:3000) again. There is no separate linter configured.

## File placement

Extract the ZIP as-is. To copy files into an existing empty directory, preserve these paths and place `package.json` and `package-lock.json` at its root.

| Location | Contents |
| --- | --- |
| `app/page.tsx` | Home, language selector, navigation, notices and urgent help |
| `app/explore.tsx`, `app/map.tsx` | Searchable directory, filters, location and live map |
| `app/report.tsx`, `app/track.tsx` | Three-step report, photo preview, confirmation and private tracking |
| `app/staff.tsx` | Staff sign-in, inbox, report details, filters, notes and notice publishing |
| `app/ui.tsx`, `app/layout.tsx`, `app/style.css` | Shared components, fonts, layout and responsive styling |
| `app/api/[...path]/route.ts` | Same-origin server API and workflow |
| `lib/db.ts`, `lib/security.ts` | SQLite schema and credentials/token handling |
| `lib/directory.ts`, `lib/text.ts` | Sample place data and interface translations |
| `public/lavasa.webp` | Supplied cityscape optimized for the website |
| `scripts/seed.ts`, `scripts/dev.mjs` | Seed the database and start the dev server |
| `.env.example`, `next.config.ts`, `tsconfig.json`, `postcss.config.mjs`, `next-env.d.ts` | Environment template and build configuration |

## Map, reports and live services

- **Map** — The interactive map uses OpenFreeMap by default and requires internet access. To use MapTiler instead, create an origin-restricted public API key on the [MapTiler API keys page](https://docs.maptiler.com/guides/developer/credentials/api-key/), paste it into `NEXT_PUBLIC_MAPTILER_KEY` in `.env`, and restart dev or rebuild production. Live deployments require HTTPS for browser geolocation. Directions open an approximate point in OpenStreetMap. The sample coordinates, public toilet, facility opening hours and accessibility details require field verification before visitor use.
- **Private tracking** — Save the private link shown at confirmation. The public reference identifies the case. A separate random key controls access, and its hash is stored in SQLite. The private link keeps the key in the browser URL fragment and sends it to the same-origin tracking API in a POST body. Internal notes and staff photos are excluded from visitor responses.
- **Initial response** — The demo clock runs continuously for three hours from receipt. A staff assignment, status change, or visitor-visible staff reply records the first human response. An automatic receipt does not stop it. The overdue filter evaluates deadlines when the inbox loads. Repair estimates appear only if entered by staff.
- **Demo inbox** — Receipts, staff replies, and simulated forwarding are saved in SQLite. Nothing is sent outside the app. The demo receipt contains the reference. The confirmation screen supplies the private link.
- **Live operation** — Confirm asset ownership, the responsible maintenance team, intake channel, and permission to share case data before adding an adapter for live forwarding. For live email, add an authenticated provider such as Resend, a verified sending domain, a server-only API key, and a delivery webhook. For a public launch, add production authentication, staff roles, token expiry/reissue, scheduled escalation jobs, persistent abuse controls and operator monitoring.
- **Storage and scope** — This local build uses Next.js, TypeScript, Tailwind CSS, MapLibre and SQLite. The no-credential SQLite path covers reports, staff sessions, history, notices, photos and the demo inbox. Supabase Auth/PostGIS/Storage, production routing, duplicate linking, live notices from authorities, third-party messaging and multilingual operational notices are future integrations. The visitor labels are localized, and free text remains in its original language. The supplied hero and its category crops are labeled illustrations.

## Two-minute demo

| Time | Show and say |
| --- | --- |
| 0:00–0:25 | Open the homepage at phone width. Switch to Marathi or Hindi and open **Toilets**. Show the directory fallback and point out that the sample listing is marked unverified. |
| 0:25–0:55 | Select **Report near this place**, pick **Pothole**, enter a description and landmark, add a sample photo, then review and submit. Copy the private link. Explain the three-hour initial response target. |
| 0:55–1:30 | Open **Staff dashboard** in another tab. Use **Overdue only** to show the seeded streetlight report. Turn the filter off, open the new case, assign it to Demo Road Maintenance, add a visitor-visible update, and save. Then mark it resolved with a short resolution note. Show the **Demo inbox** if simulated forwarding was selected. |
| 1:30–2:00 | Refresh the private tracking link to show the resolved timeline. Open **Track** with only the reference and show the key requirement. Return home to point out SDG 11 for safer public spaces, SDG 6 for sanitation and drainage, and SDG 12 for litter reports. |
