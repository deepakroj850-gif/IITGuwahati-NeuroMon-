
Deepak kumar 
manshi
ekta 
 Spend It Right

Spend It Right is a responsive frontend demo for AI-native creator campaign planning, built with Next.js App Router, TypeScript, Tailwind CSS, Lucide React, and Recharts.

## Run locally

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Use `npm run lint`, `npx tsc --noEmit`, and `npm run build` to validate the app.

## Deploy

This frontend is ready for a standard Next.js deployment (for example, Vercel):

1. Push the project to a Git provider and import it into your deployment provider.
2. Keep the project root as the repository root; use the detected Next.js framework settings.
3. Build with `npm run build` and serve with `npm run start` (the default Next.js output is `.next`).
4. No environment variables are required for the demo frontend.

Node.js 20.9 or later is required. The production build is statically rendered where possible.

## Routes

- `/` — product landing page
- `/dashboard` — sample campaign overview, metrics, chart, and creator shortlist
- `/campaign/new` — validated campaign brief form and local demo plan generation
- `/analysis` — Trend Scout, Influencer Intel, and Campaign Auditor demo outputs
- `/creators` — anonymized creator recommendations with search, filters, and sorting
- `/budget` — editable creator allocations and local budget recalculation
- `/reports` — clearly labelled estimates and simulated results with CSV export
- `/copilot` — local, rules-based conversational demo
- `/settings` — editable profile, brand, notifications, and integration status

## Demo data and integrations

Sample campaign and creator records live in `src/lib/demo-data.ts`. All creator identities, prices, metrics, predictions, and risk signals are illustrative; no external API calls are made. The campaign builder, budget planner, reports export, and co-pilot use browser-side demo behavior only.

FastAPI integration remains future work: define typed request/response contracts for campaign generation, creator discovery, prediction and audit services; replace local demo logic with server-side calls; add secure authentication and API key handling; and distinguish persisted campaign outcomes from estimates.
