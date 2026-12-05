# Dreamlog

A private, offline-first dream journal that runs as a single HTML file and an installable PWA.

**Website:** https://dreamlog-pi.vercel.app

## Privacy model

- No accounts, sync, analytics, ads, or backend.
- Dream entries live in `localStorage` under `dreamlog.v1` only.
- The hosted version is still local to the browser origin; nothing is sent to a server.
- Use **Save a copy of my entries** / **Restore a backup** to move data between devices or origins.

## Features

- Capture dreams with optional title, people chips, and three 7-point scales.
- Draft rescue while the capture sheet is open.
- Edit original dreams and delete with a timed undo.
- Paged dream list with search plus tone / when / rewrite filters, custom date range, multi-person filter, and sort modes.
- Patterns view: people, tone trends, people × tone, recurring words/symbols, calendar-week rhythm.
- Rewrite studio: stuck moment, prompt angles, read-aloud pace, version history, check-ins, printable page.
- Weekly check-in: the nine-item Nightmare Severity Index (0–20), with per-part scores, a trend strip and a comparison to the first one.
- JSON backup import/export with merge-by-`id`.
- On-this-day memories from earlier years.
- Installable PWA with offline caching via `manifest.webmanifest` and `sw.js`.
- Light/dark theme toggle, persisted per device.

## Repo layout

- `dreamlog.html` — the entire app; no build step.
- `manifest.webmanifest`, `icons/` — PWA install metadata.
- `sw.js` — offline cache; network-first for pages, cache-first for assets.
- `vercel.json`, `.vercelignore` — static hosting config.
- `devin-handover.md` — private implementation notes; intentionally not deployed.

## Run locally

```powershell
start dreamlog.html
```

Or serve the folder and open `dreamlog.html` over HTTP for service-worker testing.

## Deploy

Manual production deploy:

```powershell
vercel deploy --prod --project dreamlog
```
