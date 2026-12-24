# Forge: Accountability Tracker

> Build habits with friends, check in every day, earn points and climb the tiers together.

![Status](https://img.shields.io/badge/status-work_in_progress-orange) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## Features

- **Activities:** daily, weekly or custom habits with their own rules, reminder time, reward and penalty
- **Check-ins:** mark an activity completed or missed, and your points change to match
- **Tiers:** Bronze, Silver (500), Gold (1,500), Platinum (4,000) and Diamond (8,000 points)
- **Allies:** find friends and compare points on the leaderboard
- **AI suggestions:** Gemini suggests habits that fit yours and writes a short motivational line, with built-in fallbacks if the API is unavailable

## How it works

```mermaid
flowchart LR
    U[User] --> A[Create or join an activity]
    A --> C{Daily check-in}
    C -- completed --> P[Add reward points]
    C -- missed --> N[Take penalty points]
    P --> T[Tier and leaderboard]
    N --> T
    T --> S[(Browser localStorage)]
    G[Gemini API] -. habit ideas and quotes .-> U
```

All data lives in the browser's `localStorage`. The store class is shaped like a database client so a real backend can replace it later.

## Tech stack

React, TypeScript, Vite, Google Gemini (`@google/genai`)

## Getting started

```bash
git clone https://github.com/Mad-iii/Accountability_tracker.git
cd Accountability_tracker
npm install
echo "GEMINI_API_KEY=your_key" > .env.local   # optional, for AI suggestions
npm run dev
```

## Project structure

```
App.tsx            screens: dashboard, allies, tiers, profile
components/        activity card and layout
services/          local data store and Gemini client
constants.tsx      tier thresholds and icons
types.ts           data model
```

## Limits

- Friends and leaderboards only work inside one browser, because there is no server yet.
- The Gemini key is built into the page, so use this locally rather than hosting it publicly with a real key.

## License

MIT. See [LICENSE](LICENSE).
