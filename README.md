# CSSD Sterile Management System

Static HTML/CSS/JS web app (no build step, no backend). Data is stored in the browser (`localStorage`).

**Demo logins** — admin: `admin@cssd.local` / `admin123` · staff: `staff@cssd.local` / `staff123`
(Front-end only demo auth. Change the seed users in `js/config.js`; use a real backend for production hospital data.)

## Run locally
    python3 -m http.server 8000      # then open http://localhost:8000
(Camera scanning needs `localhost` or HTTPS.)

## Workflow (unidirectional)
Intake → Decontamination → Cleaning → Inspection → Packing → Sterilization → Sterile Store → Issued.
Instruments auto-retire when `current_uses` reaches `max_lifespan` (counted on each completed sterilization cycle).

## Structure
`js/config.js` (keys, seed data, audit log — load first) · `auth.js` · `i18n.js` (EN/TA/HI) · `search.js` · `scanner.js` (camera) · one JS file per page.
