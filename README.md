# Orbit — Goal Tracker

A single-page goal tracker built around one idea: **only a few goals belong in the center.**

## The visual model

- **Concentric tier rings** radiate from the center:
  - **Core** (center, gold) — what this season is about
  - **Inner circle** (middle ring, blue) — close, but not central
  - **Outer circle** (outer ring, green) — on the radar
- **Focus goals** render as large circles clustered in the center — these are the goals you're actually pursuing this season. The cluster scales to hold however many you mark as focus.
- Every other goal is a **smaller circle orbiting** on its tier's ring.

## Features

- Add, edit, and delete goals with notes
- Assign each goal a tier and optionally mark it as a focus goal
- Click any circle (or list item) to edit it
- Everything persists in your browser via localStorage — no server, no accounts

## Running it

It's a single static file. Open `index.html` in a browser, or serve it:

```sh
python3 -m http.server 8000
# → http://localhost:8000
```

## Install as an app (PWA)

Orbit is a progressive web app. When served over HTTPS (e.g. GitHub Pages), you can install it:

- **Phone**: open the site, then "Add to Home Screen" (Safari share menu on iOS, Chrome menu on Android)
- **Desktop**: click the install icon in the browser address bar

It works offline after the first visit — a service worker caches the app, and goals live in localStorage.
