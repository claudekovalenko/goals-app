# Orbit — Goal Tracker

> **Orbit now lives inside [Vision](https://github.com/claudekovalenko/vision).**
> Goals belong with the vision they serve, so the two apps have been consolidated into one.
> In Vision each goal is *anchored to a vision target* rather than floating on its own, and
> the hub shows every goal traced back to what is central — or drifting, if it is anchored
> to nothing.
>
> **Nothing is lost.** Both apps are served from the same origin on GitHub Pages, so opening
> Vision carries your Orbit goals across automatically; they arrive unanchored, ready to tie
> to a target. If you use Orbit from somewhere else, hit **Export goals** here and use
> **Import a backup** in Vision.
>
> This app stays up and readable in the meantime. New work happens in Vision.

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
