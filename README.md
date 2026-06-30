# Trading Floor

AI-powered investment intelligence for retail investors. Trading Floor closes the intelligence gap between institutions and the 76M+ underserved retail investors in the US — personalized stock picks, risk analysis, and live market data, all matched to your individual investor profile.

> **Private beta.** AI-generated picks are for educational purposes only and are not financial advice.

## Features

- **Personalized investor profile** — a short risk questionnaire builds your profile (risk tolerance, goals, time horizon, experience, preferred sectors).
- **AI stock picks** — [Claude](https://www.anthropic.com/claude) generates 5 personalized picks matched to your profile, each with conviction, target price, reasoning, and a profile-match score.
- **Wild card picks** — algorithm-discovered, high-upside opportunities most retail investors overlook.
- **Risk analyzer** — score any ticker against *your* specific profile, with a breakdown of risk factors and profile alignment.
- **Live market data** — real-time quotes and a market overview powered by Alpaca Markets (with a graceful mock-data fallback).

## Tech stack

- **Framework:** Next.js 16 (App Router) + TypeScript
- **Styling:** Tailwind CSS v4
- **State:** Zustand (profile persisted to localStorage)
- **Charts:** Recharts
- **AI:** Claude API (`@anthropic-ai/sdk`) — `claude-sonnet-4-6`
- **Market data:** Alpaca Markets REST API

## Getting started

```bash
npm install
cp .env.local.example .env.local   # add your API keys
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). You'll be routed through onboarding, then into the dashboard.

### Environment variables

| Variable | Required | Purpose |
| --- | --- | --- |
| `ANTHROPIC_API_KEY` | **Yes** | Powers AI picks, wild cards, and risk analysis |
| `ALPACA_API_KEY` | No | Live market data (falls back to mock data if unset) |
| `ALPACA_SECRET_KEY` | No | Live market data |

The app runs without Alpaca keys — market endpoints automatically return realistic mock data so you can develop the full UI with only an Anthropic key.

## Project structure

```
src/
  app/
    onboarding/        5-step profile questionnaire
    dashboard/         overview, picks, wildcards, risk, market, profile
    api/
      picks/           POST — Claude generates picks / wild cards
      market/          GET  — Alpaca snapshots (mock fallback)
      risk-score/      POST — Claude risk analysis for a ticker
  components/          layout, dashboard widgets, UI primitives
  lib/                 alpaca + claude clients, formatting utils
  store/               zustand profile store
  types/               shared TypeScript types
```

## Disclaimer

Trading Floor is in private beta and is **not** a registered broker-dealer or investment adviser. Nothing in this app constitutes financial advice. Past performance does not guarantee future results.
