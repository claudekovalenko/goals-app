# Orbit — Goal Tracker

A single-page goal tracker built around one idea: **only a few goals belong in the center.**

## The visual model

- **Concentric tier rings** radiate from the center:
  - **Aggressive growth** (center, gold) — the goals you're going hard after this season
  - **Mild growth** (middle ring, blue) — steady improvement
  - **Maintenance** (outer ring, green) — things you keep running, not growing
- **Focus goals** (max 3) render as large circles clustered in the center — these are the goals you're actually pursuing this season.
- Every other goal is a **smaller circle orbiting** on its tier's ring.

## Features

- Add, edit, and delete goals with notes
- Assign each goal a tier and optionally mark it as a focus goal
- Hard cap of 3 focus goals — the app pushes back if you try to add a fourth
- Click any circle (or list item) to edit it
- Everything persists in your browser via localStorage — no server, no accounts

## Running it

It's a single static file. Open `index.html` in a browser, or serve it:

```sh
python3 -m http.server 8000
# → http://localhost:8000
```
