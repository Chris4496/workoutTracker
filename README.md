# Workout Tracker

An offline-first, mobile-friendly Progressive Web App (PWA) for fast, frictionless strength-training set logging—no accounts, no ads, and local-only persistence.

- **Live App:** [workout.chriskwok.dev](https://workout.chriskwok.dev)
- **Project Write-up:** [chriskwok.dev/projects/workout-tracker](https://chriskwok.dev/projects/workout-tracker)

## Features

- **Installable Offline PWA:** Add to home screen and log sets without a network connection; all workout records persist locally on device.
- **One-Screen Logging:** Large touch targets designed for logging reps and weights quickly between sets.
- **Workout History & Settings:** Dedicated Record, History, and Settings tabs per exercise.

## Tech Stack

- Svelte, Vite, Tailwind CSS
- `svelte-spa-router`, `vite-plugin-pwa`

## Local Development

```bash
git clone https://github.com/Chris4496/workoutTracker.git
cd workoutTracker
npm install
npm run dev
```

Build for production:

```bash
npm run build
```
