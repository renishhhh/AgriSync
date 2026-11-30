# AgriSync

Agricultural demand and supply intelligence for farmers. Individual data stays private; only aggregated taluka statistics are shared.

**Live demo:** https://YOUR-USERNAME.github.io/agrisync/

## What the demo shows
- Taluka crop statistics with expected supply, demand, gap and risk
- Privacy threshold: crops grown by fewer than 5 farmers are hidden
- Coverage shown next to every total; risk hidden when coverage is low
- Crop registration with unit conversion to hectares, duplicate and land-area checks
- Crop failure and deletion workflow with a 15-day schedule
- Admin settings for vigha conversion, yield and demand
- English, Gujarati and Hindi labels

All data is sample data. This is a front-end prototype with no backend.

## Run locally
Open `index.html` in a browser.

## Planned stack
React + TypeScript, FastAPI, PostgreSQL with PostGIS, Leaflet, Recharts.

## Roadmap
1. Registration, login (OTP), land and crop registration
2. Verification, privacy checks, failure and deletion workflow
3. Analytics and taluka dashboard
4. Market price and demand data
5. More talukas, then district and state level

## Built with
Planning and prototype built with Claude (Anthropic).
