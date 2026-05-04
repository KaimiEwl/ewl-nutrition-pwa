# EWL Nutrition PWA

![Project preview](docs/screenshots/preview.png)

A mobile-first nutrition planner for quick day editing, product search, calendar history, profile-based macro targets and calm daily use.

## Demo

- GitHub: https://github.com/KaimiEwl/ewl-nutrition-pwa
- Live demo: https://KaimiEwl.github.io/ewl-nutrition-pwa/
- Video: planned
- Case notes: see `docs/architecture.md`

## What it shows

This project shows product UX, Next.js app structure, local persistence and clean mobile workflows.

## Features

- Today screen with calories, targets and macro progress
- Plan screen for daily food editing
- Calendar history with compact stats
- Profile-based macro target recalculation
- Local persistence with a repository layer that can be replaced later

## Tech stack

- Next.js
- React
- TypeScript
- Tailwind CSS
- localStorage
- GitHub Pages

## Local setup

```
npm install
npm run dev
```

## Verification

```
npm run lint
npm run build
```

## Status

Portfolio export. Data is local to the browser and there is no production backend in this version.

## Security and cleanup

This public repository is a clean portfolio export. It intentionally excludes production secrets, local databases, logs, generated media, backups, runtime folders and private deployment artifacts.
