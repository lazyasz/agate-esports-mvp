# Agate Esports Registration MVP

Multi-page web prototype built iteratively during a summer internship (Weeks 1–4) to model tournament discovery, player/team registration, confirmation flows, and basic admin management for Agate Esports.

Companion presentation deck (archived): [agate-presentation](https://github.com/lazyasz/agate-presentation).

> **Scope & attribution note:** Front-end prototype only. Authentication and persistence run locally in browser `localStorage` with mock demo accounts (`js/db.js`)—not a live backend or real credential store. Code reflects internship work and assisted prototyping.

## Key Artifacts

- [Project Brief](docs/project-brief.md) — User journeys, Week 1 to Week 4 iteration focus, and MVP boundaries.

## Pages Included

- `index.html` — Landing page and overview
- `tournaments.html` — Tournament browsing
- `login.html` / `register.html` — Mock auth screens
- `team-registration.html` / `confirmation.html` — Team signup and confirmation flow
- `admin.html` — Administrative overview

## Repository Structure

```text
agate-esports-mvp/
├── css/styles.css     Shared styling
├── docs/              Project brief and iteration summary
├── js/                Client-side state, mock API, validation, and admin logic
├── scripts/           Local PowerShell static server (serve.ps1)
└── *.html             Static pages (kept at root so relative links work directly)
```

## Local Setup (Reference)

Open `index.html` directly in a browser, or serve locally via PowerShell:

```powershell
./scripts/serve.ps1
```
