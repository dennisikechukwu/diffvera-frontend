# Diffvera · Frontend

**The dashboard for Diffvera: connect GitHub, review pull requests and manage your team's architecture rules.**

![Nuxt](https://img.shields.io/badge/Nuxt-4-00DC82?logo=nuxtdotjs&logoColor=white)
![Vue](https://img.shields.io/badge/Vue-3-4FC08D?logo=vuedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?logo=tailwindcss&logoColor=white)

**Live:** https://diffvera.vercel.app · Backend: [diffvera-backend](https://github.com/dennisikechukwu/diffvera-backend)

## What's inside

- **Landing page:** hero with a sample review, how it works, features, architecture rules and FAQ.
- **GitHub onboarding:** sign in with GitHub, install the app and choose repositories.
- **Review workspace:** repositories, pull requests, review history and a multi-file review view with a file navigator, severity and category filters, and highlighted code evidence.
- **Feedback and rules:** give feedback on findings, and create or edit architecture rules per repository.
- **Dashboard:** KPIs and a 7 or 14 day review activity chart, built without a chart library.

## Built with care

- Keyboard-friendly custom select, accessible dialogs and visible focus everywhere
- Motion that respects reduced-motion settings, and pages that stay readable without JavaScript
- A single typed service layer for the Spring Boot API

## Tech stack

Nuxt 4 · Vue 3 · TypeScript · Tailwind CSS 4 · Hugeicons

## Run locally

```bash
npm ci
npm run dev        # http://localhost:3000
npm run typecheck && npm run lint && npm run build
```

Start the [backend](https://github.com/dennisikechukwu/diffvera-backend) for live data.

## Author

Built by [Dennis Ikechukwu](https://github.com/dennisikechukwu) · [dennislab.me](https://www.dennislab.me)
