# Vita

A phone-first app for logging strength workouts and tracking lab biomarkers in one place.

<img src="assets/vita-home-up-next.jpg" alt="Home screen with the next workout" width="320">

The source code is private. This repo shows what it does and how it works.
Every screenshot here uses invented data.

## The problem

Gym logging apps make you type numbers between sets.
Health apps keep lab results in a separate silo, away from your training.
Vita treats logging as confirming last session's numbers with one tap, and puts lab trends next to training history.

## How it works

The client is a React PWA built for one-handed use at the gym.
It talks to a FastAPI backend, and Postgres holds programs, workouts, sets and lab readings.
Logging works offline: the client queues each set with an idempotency key and replays it later.
A reload or a dropped connection still produces exactly one row per set.
A program is a queue, so a missed day shifts the plan instead of skipping a session.
Lab PDFs are read by a model, shown for review, and saved only after you confirm.
Photos are stored on disk and mirrored to cloud storage, with a nightly reconcile job.

```mermaid
flowchart LR
  A["React PWA"] --> B["Offline set queue"]
  B --> C["FastAPI"]
  C --> D["Postgres"]
  C --> E["Model reads lab PDFs"]
  C --> F["Photo mirror"]
  C --> G["Web push"]
  G --> A
```

## Screens

Lab panels, one biomarker trend with its range bands, and an exercise form guide:

<img src="assets/vita-health-panels.jpg" alt="Health panels" width="260"> <img src="assets/vita-biomarker-trend-bands.jpg" alt="Biomarker trend" width="260"> <img src="assets/vita-exercise-form-guide.jpg" alt="Exercise form guide" width="260">

## Stack

TypeScript, React 19, Vite, Tailwind, TanStack Query, Recharts, Workbox, Vitest, Playwright, Python, FastAPI, Postgres, web push, Cloudflare R2, Claude API, launchd.

## Scale

Counted on 2026-12-03.

| | |
| --- | --- |
| Commits | 626 since 2026-07-29 |
| Front end | 47 screens, about 59,000 TypeScript lines |
| Back end | 42 route modules, 32 migrations, about 27,000 Python lines |
| Tests | 1,663 Python tests, 153 web unit test files, 8 end-to-end suites |
| Content | 865 exercise form guides |

## What was hard

**Rest-timer pushes vanished on iOS.**
Apple accepted every push, but the service worker hid notifications when a window reported focus.
An installed iOS PWA reports focus while in the background, so the check now also requires a visible page.

**Turning on cloud photo storage without breaking reads.**
Switching the storage backend would have pointed 312 existing photos at an empty bucket.
It became a mirror instead: write to both, read from disk, fall back to the bucket, and reconcile nightly.

**Importing a real trainer program.**
A real 73-line program exposed six exercise matches that were silently wrong, which a test fixture never hit.
Timed and distance sets are now their own types, trainer notes are kept, and matching proposes but never decides.

## Status

Live and in daily use since 2026-07-31 as an installable web app. A native wrapper is scaffolded but not shipped.
